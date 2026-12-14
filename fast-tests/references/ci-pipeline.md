# CI/CD pipeline optimization

Push standalone CI wall clock (`pull_request` and `push: main`) toward its theoretical hardware floor without weakening security, live-data, or contract checks.

## 1. Compute the theoretical lower bound before tuning

A pipeline that applies every technique below and still takes 10 minutes is still wrong. Before editing any workflow, bound the minimum achievable makespan from first principles (Graham/Brent DAG work–span theorem) with setup, artifact transfers, and cross-pool dependency edges modeled inside the DAG:

```text
T_floor = max(T_span_DAG, max_r (T_work_min(r) / (P_eff(r) * w_eff(r))))
```

- **`T_span_DAG`** — longest serial dependency chain through the whole workflow DAG, summing irreducible dispatch, checkout, setup, artifact transfer, and unsplittable work along that critical chain (a 300 s Linux build feeding a 300 s macOS test has `T_span_DAG >= 600 s` plus handoff overhead, never `max(300, 300)`). No shard count beats `T_span_DAG`.
- **`T_work_min(r)`** — minimal sound serial CPU work on pool `r`: the transitive closure of checks and tests whose inputs, execution environment, or check set changed since the last proven-equivalent run (`0` only when the exact check set and inputs match a verified stamp).
- **`P_eff(r)` and `w_eff(r)`** — effective free concurrent runner slots in pool `r` (`sum(floor(allocatable_i / task_reservation))` bounded by host cgroup/slice limits minus concurrent workloads) and effective intra-slot worker parallelism (`w_eff` degrades when host CPUs are oversubscribed).

Two secondary approximations guide sharding and queueing (state and verify their assumptions against measured shard makespans):

- **Bulk-arrival wave cliff vs steady-state queueing (estimate):** Under equal-duration jobs arriving together onto `P_eff` idle identical slots (`D^[N]/D/c`), offering `N = |matrix_axes| * k + |siblings|` concurrent jobs yields wave wait `T_queue ≈ (ceil(N / P_eff) - 1) * T_shard` (zero while `N <= P_eff`, jumping by a wave once `N > P_eff`; reserving 1 slot is optional headroom for concurrent runs; mixed-duration siblings smooth the step). Across concurrent PR batches arriving at rate `λ` (`M^[N]/G/c`), steady-state utilization uses the full batch service sum: `ρ = λ * E[sum_i S_i] / c < 1`.
- **Shard knee (`k*`, estimate):** Assuming balanced shards, no queueing, and incremental setup `c_setup` (plus fan-out + fan-in gate latency `c_hop`), `T(k) ≈ c_hop + c_setup + T_slot / k` bounded below by `T_span_DAG`, where `T_slot = T_work_min / w_eff`. Fanout beats 1-hop inline only when `T_slot > (k / (k - 1)) * (c_hop + c_setup)`, and stops paying once `T_slot / k <= max(T_span, budget)`.

Separate three measured clocks on real standalone PR and push runs — **queue wait** (`started_at - created_at`), **job wall clock** (`completed_at - started_at`), and **observed makespan** (`max(completed_at) - run_created_at`, which includes queue delay and is not `T_span_DAG`) — then diagnose `T_actual - T_floor`:

| Dominant gap term | What it proves | Primary lever |
| --- | --- | --- |
| `T_queue >> T_dispatch` | Wave overflow (`N > P_eff`), multi-axis matrix burst, or stranded node capacity | Allocatable bin-packing, matrix-aware concurrency ceiling (Section 3) |
| `T_setup >> c_min` | Multi-hop handoffs, archive cache I/O, or per-shard duplicate work | Hop elimination (Section 2), static dedup & host caches (Sections 4–5) |
| `T_span_DAG` dominates | Serial cross-pool chain, monolithic build, unsplit mega-test, or repeated stateful setup | DAG flattening, node expansion (Section 4), incremental builds & env stamps (Section 5) |
| `T_work_min / (P_eff * w_eff)` dominates | Running unaffected tests, duplicating portable tests on scarce OS, or CPU oversubscription | Affected selection, exact-diff cross-OS peer complement, elastic LPT shards (Sections 3–4) |

Keep **"meets latency SLO"** separate from **"close to `T_floor`"** — a 10-minute pipeline with a 10-minute floor is still unacceptable if the SLO is 2 minutes (it means the architecture/DAG itself must change, not merely tuning around the current floor).

## 1b. Cold-start acceptance & proof of equivalence (new repos)

A brand-new repository has no trusted affected graph, duration DB, or warm cache. Do not enable skips or node expansion until proven safe:

1. **Start full and cold:** run the complete suite cold on both `pull_request` and `push: main`, recording the job DAG, per-host CPU/RAM peaks, queue wait, and cold/warm end-to-end latency against an explicit latency SLO tracked mechanically.
2. **Prove equivalence before skipping:** a tree stamp may skip only checks whose **check set, inputs, and execution environment** match what produced the stamp (never let a narrow PR check set suppress main-only Python versions, packaging, audit, or SBOM jobs).
3. **Never expand stale node IDs blindly:** historical test timings may place whole files, but splitting a file into individual node IDs is sound only when neither the file, any `conftest.py`/pytest config/test helper, nor any source dependency of that file changed since the recording (or when generated from a fresh collection manifest for the exact commit and environment).

## 2. Eliminate hops before tuning inside a job

Every job boundary adds runner spin-up, checkout, and handoff latency (`T_hops`).

| Case | Pattern | Effect |
| --- | --- | --- |
| Identical verified merge tree on `push: main` | **0-hop dedupe:** stamp the verified PR merge-tree SHA; skip re-running when `push: main` matches it | Push finishes in one preflight step (`T_work_min = 0`) |
| Small PR or docs-only change (`T_slot <= (k / (k - 1)) * (c_hop + c_setup)`) | **1-hop inline:** run affected checks directly inside `plan`, stamp, and skip the fan-in gate | Avoids fan-out and gate spin-up |
| Multi-job matrix needing compiled binaries | **Zero serial prebuild hop:** launch matrix jobs directly after `plan` with incremental compiler caches instead of compiling and uploading large test artifacts on one VM | Cuts a full build and transfer hop off the critical path |

Fan out only when parallel speedup exceeds runner spin-up and gate overhead.

## 3. Match workload to hardware, bin-packing, and cross-OS complement

- **Allocatable bin-packing:** Size runner task reservations against measured `allocatable - reserved` node capacity (`sum(floor(C_i / r))`) while respecting host cgroup/slice memory caps (`slots_on_host * mem_req <= slice_mem_max`) and capping intra-slot worker counts (`w`) to allocated vCPUs. Fitting a full shard wave inside `P_eff` removes whole-wave queue cliffs at zero hardware cost without OOM or CPU thrash.
- **Performance-core QoS and soft host affinity:** Run CI at normal/default QoS (never background or efficiency-core tiers on hybrid CPUs). Route native builds and simulator jobs to the fastest idle host with soft affinity so standalone runs land on fast silicon and overflow only when busy.
- **Platform split:** Run portable stdlib, lint, and unit checks on cheap Linux pools, guard the split in the suite, and path-gate scarce native/GPU/simulator jobs to changed platform files (running full on dispatch or unreadable base).
- **Sound cross-OS peer complement:** When a scarce OS (macOS, Windows, GPU) runs a superset of portable tests already verified on Linux, subtract the peer's covered set only under three strict invariants: (1) on selective PR runs, subtract **only** targets the peer will actually select and run for **this** diff (`peer_affected = ran(peer, pr_diff)`), never every node the peer ever ran historically (otherwise a shared test whose dependency on an edited module exists only on the scarce OS is skipped by both OSes); (2) `dirty` **always** includes the current diff (`merge-base..HEAD`) so new or edited tests are never dropped or narrowed to stale item IDs; (3) fail closed whenever `dirty` touches shared test config, any `conftest.py`, or test helpers, or whenever a lagging peer stamp crosses non-test source edits.
- **Matrix-aware concurrency ceiling:** Keep total offered parallel jobs `N = |matrix_axes| * k + |siblings|` strictly below free pool slots (`N <= P_eff - 1`) — divide shard caps by matrix width (e.g., Python/OS versions) and subtract sibling jobs so a multi-axis dispatch never triggers a wave-2 queue cliff.

## 4. Balance shards and deduplicate per-shard work

- **Duration-weighted elastic LPT:** Pack targets across `min(slot_cap, ceil(T_slot / budget_s))` shards using recorded test durations (falling back to file size when recordings are absent), never hardcoded tier counts or filename round-robin.
- **Mega-file node expansion:** When an unchanged test file exceeds `total_weight / shards` and recorded item metadata is current, expand it into test node IDs so its tests spread across shards and lower `T_span`.
- **Once-per-run static checks inside one entrypoint:** Keep a single gate command for local and CI parity, but run repo-wide static checks (lint, import/architecture boundaries, schema checks) once on shard `1/N` (and on local or 1-hop inline runs) via a dedicated opt-in skip flag on shards `2/N..N/N`. Short-circuit pre-staged virtualenv sync (via a repo-specific flag, never overloading standard tool env vars) and exact-revision browser/tool presence probes before invoking package managers.
- **Separate real-clock / sleep-bound tests:** Size per-package shard counts so tests with real-time waits or deadline bounds never collide in the same worker bucket.
- **Serialize shared-output writers:** Keep steps that mutate a shared build directory serialized in one job so concurrent writers never race, while sharding read-only unit suites in parallel.
- **Single metadata reader:** Have `plan` read test-impact metadata once and pass target lists to shards so every shard does not re-restore the same cache.

## 5. Runner caches, incremental builds, and environment stamps

- **Host-local caches:** Keep dependency and compiler caches off remote archive round-trips (host-local CoW/hardlink clones on self-hosted runners; source-hashed incremental compiler caches on hosted runners). See `references/pre-warming.md`.
- **Incremental compilation on mtime-preserving slots:** When a persistent build workspace syncs ephemeral checkouts via checksum-preserving mirror (`rsync -rc`), compile in **incremental** mode (never whole-module/full-rebuild mode) so unchanged object and module artifacts survive across runs and `T_span` scales with changed files rather than repo size.
- **Content-addressed pure-check memoization:** Memoize pure whole-tree checks (whole-app typecheck, codegen, static schema checks) in a host cache keyed by `(compiler_version, sdk_version, target_flags, sorted_input_hashes)` so unchanged inputs complete in ~0s. Never swallow hash-command errors, and bound disk growth with scheduled eviction.
- **Stateful persistent-environment stamps:** On long-lived emulators, simulators, browsers, or containers, stamp slow idempotent one-time configuration (UI/locale/accessibility settings, seeded schema, daemon warm-up) **only after the setup command succeeds** (guard explicitly where shell `set -e` is disabled inside `if` conditions) and store the stamp inside the instance's own data directory (or invalidate on every erase/recreate path). See `references/persistent-environments.md`.

## 6. Non-negotiable guardrails

- Never skip, weaken, or path-exclude security, live-data, or contract suites.
- Keep the fan-in gate fail-closed (`if: always()`, requiring `success` for expected jobs and accepting `skipped` only for legitimate path-gated skips — never `startup_failure`, `cancelled`, or `continue-on-error: true`).
- Enforce workflow hygiene mechanically (`zizmor`, `actionlint`, and repo contract checks) rather than prose alone.
