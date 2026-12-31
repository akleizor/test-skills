# CI/CD pipeline optimization

Push standalone CI wall clock (`pull_request` and `push: main`) toward its hardware floor without weakening security, live-data, or contract checks. Sections 1-4 are the portable core; Section 5 holds two audited deployment recipes (hosted ephemeral VM + remote CAS; a self-hosted Nomad / testmon / macOS-simulator stack).

## 1. Bound the work, separate clocks, price contention

Model setup, artifact transfers, and cross-pool edges inside the DAG, then bound makespan with Graham/Brent:

```text
T_floor = max(T_span_DAG, max_r (T_work_min(r) / (P_eff(r) * w_eff(r))))
```

- `T_span_DAG`: longest serial dependency chain (dispatch, checkout, setup, transfer, unsplittable work). A 300 s build feeding a 300 s test has `T_span_DAG >= 600 s` plus handoff, not `max(300, 300)`.
- `T_work_min(r)`: minimal sound serial CPU work on pool `r` - transitive closure of checks/tests whose inputs, environment, or check set changed since a proven-equivalent run; `0` only with an exact verified stamp.
- `P_eff(r)` / `w_eff(r)`: effective free slots and intra-slot workers. `P_eff` is capacity after reservations/shared slice limits, not installed cores; `w_eff` degrades under oversubscription.

Approximations to validate against measured waits and shard makespans:

- Bulk-arrival wave cliff: `N = |matrix_axes| * k + |siblings|` on `P_eff` idle slots gives `T_queue ≈ (ceil(N / P_eff) - 1) * T_shard` (zero while `N <= P_eff`, then a wave); concurrent PR batches at rate `λ` need `ρ = λ * E[ΣS_i] / c < 1`.
- Shard knee: balanced, no-queue `T(k) ≈ c_hop + c_setup + T_slot / k` (bounded by `T_span_DAG`). Fan-out beats 1-hop inline only when `T_slot > (k / (k - 1)) * (c_hop + c_setup)` and stops paying once `T_slot / k <= max(T_span, budget)`.

**Cost and burst contention.** Capacity is shared and bursty; formulas are estimates, not guarantees `N <= P_eff - 1`. Keep headroom and cap fan-out. Measure cost separately: runner-seconds per landing, failed/rerun shares, dedupe hit rate, p50/p95 duration. More runner-minutes is not cheaper; self-hosted pools delay user work, cloud pools bill per minute. Track cost apart from latency SLOs with one shard/budget owner.

| Clock | Definition | Includes |
| --- | --- | --- |
| Queue wait | job `started_at - created_at` (clamp negative to `0`) | scheduling, shortage, wave overflow |
| Job wall clock | job `completed_at - started_at` | checkout/setup + work, not queueing |
| Observed makespan | `max(job completed_at) - run_created_at` | queue + fan-out + gate; not `T_span_DAG` |

Do not derive queue wait from run timestamps when job timestamps exist; never label a job span as makespan. Diagnose `T_actual - T_floor`: queue wait -> capacity/spread/fan-out cap; setup -> fewer hops, once-per-run checks, caches, single metadata read; `T_span_DAG` -> flatten DAG, expand mega-tests, incremental builds, env stamps; residual work -> affected selection, optional cross-OS complement, elastic LPT shards, oversubscription. Keep **"meets latency SLO"** separate from **"close to `T_floor`"**: a 10-minute floor still misses a 2-minute SLO - change the DAG. An SLO is a named rolling-window objective over measured outcomes; a target or trend alone is not an SLO.

## 2. Generic TIA contract, shards, and static checks

Expose test-impact analysis behind one language-neutral, local/CI-shared contract. `mode` is `all` (run the superset), `selected` (run the listed targets/shards), or `none` (verified no-test change):

```json
{
  "input": {
    "changed_files": ["src/a.py", "tests/test_a.py"],
    "timing_db": {"stamp": "<commit>", "tests": {"tests/test_a.py::t": 1.2}},
    "environment": {"os": "...", "toolchain": "...", "check_set": "..."}
  },
  "output": {
    "mode": "selected",
    "shards": [{"id": "1/2", "targets": ["tests/test_a.py"]}],
    "targets": ["tests/test_a.py"]
  }
}
```

- **Fail closed:** missing/corrupt/stale/unreadable timing data, unknown path, changed test file, shared config/conftest/fixture/helper edit, or environment mismatch returns `mode: "all"`. A changed test must run even if omitted by timing data; `none` only for a verified no-test change.
- **Freshness:** skip only when the stamp covers the merge base (or exact recorded revision/environment); stale data runs the whole suite for changed unlisted tests and ignores stale peer data.
- **Elastic LPT:** pack into `min(slot_cap, ceil(T_slot / budget_s))` shards by recorded durations (file-size fallback), never tier counts or filename round-robin. Expand an unchanged mega-file into node IDs only when it exceeds `total_weight / shards` and metadata is current; changed files/config/helpers/deps keep the whole file.
- **Isolation and static checks:** separate real-clock/sleep-bound tests; serialize shared-output writers; `plan` reads metadata once and passes target lists. Run repo-wide lint/boundary/schema checks once (dedicated job overlapped with selection, or shard `1/N`), with explicit `RUN_CHECKS=0` on `2/N..N/N`, and assert the check job ran. Keep local/CI gate entrypoints identical.
- **Cold-start acceptance (new repos):** start full/cold on PR and main; record DAG, CPU/RAM peaks, queue wait, cold/warm latency vs a tracked SLO; enable skips/expansion only after proving equivalence.

## 3. Hops, scoped stamps, merge queue, post-submit bisect

| Case | Pattern |
| --- | --- |
| Identical verified tree/scope/env | **0-hop dedupe:** push skips when a same-repo unexpired scoped stamp proves the tree |
| Small PR (`T_slot <= (k/(k-1))*(c_hop+c_setup)`) | **1-hop inline:** affected checks run in `plan`, which stamps, gate skips |
| One scarce-OS job only | **2-hop solo:** `plan` names the solo job; it stamps; gate skips only on its `success`, fails on failure/cancel |
| Multiple shards | **Fan-out with no prebuild hop:** matrix jobs after `plan` use incremental compiler caches, not a single-VM build+upload artifact hop |

**Scoped stamps:** key by `(tree, check_scope, environment_digest)` - `ci-green-tree-<tree>-<scope_hash>` with `full`/`selective`, env digest, and event/ref isolation. Selective PR proof never suppresses full `main`; identical full main push in the same env may reuse proof. Guard with repository ID and refuse to stamp unless `HEAD == github.sha`. Fail closed on mismatch; narrow PR checks must not bypass main-only Python versions, packaging, audit, or SBOM.

**Merge queue and post-submit.** Serialize landing: rebase onto main or batch queued changes, test the actual merge/stack top, re-check the base before merging (never merge stale green), fall back to members if a batch fails. On main, rerun red once for flakes, compare failures test-by-test with the prior green head or bisect to the first bad commit, revert/roll back, and route to the author. Never leave main red indefinitely.

## 4. Platform split, fail-closed gates, hermeticity, flakes

**Platform split and optional peer complement.** Run portable checks on cheap Linux; select scarce native/GPU/sim work from changed evidence. Prefer an explicit marker (`pytest.mark.darwin`) plus timing/dependency data over path globs; default to running the scarce platform on missing/stale/unreadable evidence; dispatch forces the full set. Cross-OS peer complement is **optional**: subtract covered targets only when enabled, only targets the peer will select for this diff (`peer_affected = ran(peer, pr_diff)`), current diff always in `dirty`, and fail closed on shared config/conftest/helper or non-test edits across a lagging peer stamp. Otherwise run the superset.

**Fail-closed fan-in and hygiene.** Never skip/weaken security, live-data, or contract suites. Gate uses `if: always()`, requires `success` for every expected job, accepts `skipped` only for explicit path-gated/not-needed jobs, and rejects `startup_failure`, `cancelled`, `action_required`, `timeout`, and unknown states. No verdict step uses `continue-on-error: true` (only non-verdict publication like artifact upload). Enforce pinned action SHAs, least-privilege permissions, job timeouts, `persist-credentials: false`, no full remote cache action on self-hosted jobs, and canonical gate shape (`actionlint`/`zizmor` only when installed).

**Hermeticity, CAS, caches, env stamps.** Pin toolchains/lockfiles/image digests/actions; isolate secrets/home/network (dedicated user, temp HOME/TMPDIR); verify exact-revision probes first. Key immutable caches by content hash (lockfile + toolchain + flags + sync args + inputs); publish atomically (rename/symlink); read-only files cloned CoW/hardlink; last-use eviction. Persistent runners suit host-local caches; ephemeral VMs need remote CAS/artifact store/pre-baked image with digest check. mtime-preserving mirrors (`rsync -rc`) must compile **incrementally**. Memoize pure whole-tree checks by exact `(compiler_version, sdk_version, flags, input_hashes)`; unreadable base runs the check. Stamp slow stateful setup (simulator/browser settings, seeded schema, warm-up) only after success, inside the instance data dir or invalidated on erase/recreate. Reuse relocatable venv/tool caches via explicit actions/flags keyed by lockfile/toolchain, not overloaded tool env vars. Runner-side cache keying for self-hosted and ephemeral hosted runners is detailed in `references/fixtures-and-isolation.md`, Pre-warming.

**Flakes, quarantine, rollback.** Rerun failed/cancelled at most once; a rerun pass is a flake signal, not proof the original failure was irrelevant. Track attempts and rolling flake rate per test/job; compare PR failing test names with main. Quarantine **individual** flaky tests (not suites/jobs) with owner, reason, issue link, and expiry/review date; keep security/live-data/contract checks out and fix causes. Roll back red main after its one rerun instead of fixing forward.

## 5. Deployment recipes

### A. Ephemeral cloud VM + remote CAS

One fresh hosted VM per job (`runs-on: ubuntu-24.04`), no persistent state or self-hosted labels on public repos. The workflow linter enforces read-only permissions, pinned 40-char SHAs, timeouts `1..120`, `persist-credentials: false`, no job-level `continue-on-error`, canonical gate shape. `plan` runs the scoped-stamp action (same-repo), restores a lockfile-keyed relocatable venv via the venv action, runs the gate, publishes the stamp action; fallback `test` runs when not inline; `ci-gate` (`if: always()`) checks expected jobs. The venv and node_modules actions key lockfile/toolchain + OS/version + sync args, clone CoW/hardlink, publish atomically; hosted VMs discard `$HOME/.cache`, so wire keys to a remote CAS/artifact store or pre-baked image, verify digests, install on miss. Remote timing data skips only if its stamp covers the merge base, else `mode: all`.

### B. Self-hosted Nomad / testmon / macOS-simulator harness

- **QoS and placement.** The QoS helper puts interactive work at default priority, CI and automation at utility, maintenance in background. The macOS runner applies `taskpolicy`; Linux uses `ci.slice`. Nomad **spreads** Linux slots across eligible hosts. Slot arithmetic is not a bin-packing placement policy.
- **Verification hops.** `ci.yml` can reuse an equivalent full main proof (0 test hops), run a small Linux selection inside `plan` (1), or name a sole Darwin `solo_job` (2). The solo worker stamps only on success. Multiple workers require the fan-in gate. A scaffold with deployment must still prove deployment on main, even after an inline pass.
- **Platform split.** `gate-darwin` runs `pytest -m darwin`; Linux runs portable tests. The planner uses recorded dependencies, marked tests and configured forced paths to decide whether Darwin is needed. The live workflow does not pass `--exclude-peer`. Enable that optional complement only under the current-diff rules in Section 4.
- **Capacity and cost.** The slot planner counts slots by summing `min(allocatable_cpu // cpu_request, allocatable_memory // memory_request)` over eligible hosts. For known work, `shards = min(slot_cap, max_shards, ceil(serial_seconds / job_budget_s))`; no work needs zero shards. Without timings, full runs fan out and targeted runs start with one shard. The workflow sets the budget and inline cutoff, the affected-target selector supplies timings and balances shards, and the trend job reports `runner_seconds_per_landing`. That cost trend is not a latency SLO.
- **Static checks.** `plan` starts the static-check target alongside selection and waits for its result. Inline Linux tests and every Linux shard use `RUN_CHECKS=0`; there is no static-check shard. `gate-darwin` handles native tests and its separate harness checks.
- **Workers per slot.** On Linux, the planner's `--workers` intersects `nproc`, the slot reservation and finite cgroup v2 `cpu.max` quotas up the cgroup ancestry; sub-core quotas get one worker. The job wrapper passes the allocation's MHz/core budget into its separate systemd unit. On Darwin, use `max(1, min(6, performance_cores - 1))`; fall back to physical cores, then one worker. `conftest.py` can use fewer workers for small target lists.
- **Cache and recording.** Publish immutable host-local generations by rename and move the `latest` symlink atomically. Give jobs private dependency copies; reclaim idle copies without evicting a live owner. The `testmon` job checks out the triggering SHA. The testmon-data target records from the restored stamp, not the previous commit, and falls back to full recording when ancestry, coverage or shared configuration cannot support an incremental proof.

**What the SLOs measure.** The telemetry collector emits `github.job`, not workflow-run spans. The telemetry judge evaluates the following daily objectives at 95%:

| SLO | Good evidence |
| --- | --- |
| `ci-queue` | Job waited less than 60 s. |
| `ci-duration` | Non-timeout job at or below its historical p95, bounded to 60-180 s. |
| `ci-makespan` | Per CI run attempt, last non-skipped/non-cancelled job completion minus earliest observed job creation (start minus queue). No timeout; historical p95 bounded to 120-900 s. This excludes delay before GitHub created the first job. |
| `ci-flake` | Among finally successful jobs, **no observed earlier failed or timed-out attempt** for that run and task. Duplicate spans and unrelated rerun-all successes do not count as recovered failures. This is a job-level proxy, not a per-test flake rate. |
| `testmon-fresh` | Failures and timeouts count even on manual runs. For a job seen in the prior week, expect success after the latest successful landing once the two-hour grace expires. An idle or never-observed lane supplies no absence signal. A successful job span is not itself a commit stamp. |

The merge gate compares named failures with main, permits one diagnostic rerun, and rolls back a red landing. Per-test quarantine is a portable policy, not a feature of this adapter. Isolate privileged native tests in a dedicated runner account; cache simulator setup inside that simulator and invalidate its stamp on erase.
