# CI/CD pipeline optimization

Push standalone CI wall clock (`pull_request` and `push: main`) toward its theoretical hardware floor without weakening security, live-data, or contract checks.

## 1. Compute the theoretical lower bound before tuning

A pipeline that applies every technique below and still takes 10 minutes is still wrong. Before editing any workflow, bound the minimum achievable wall clock per runner pool `r` from first principles (Brent's theorem + Amdahl's law):

```text
T_floor = T_hops + max_r max(T_span(r), T_work_min(r) / (P_eff(r) * w_eff(r)))
```

- **`T_hops`** — irreducible fixed overhead per sequential job boundary (`hops * (dispatch + checkout + env restore)`).
- **`T_work_min(r)`** — information-theoretic minimal serial CPU work on pool `r`: only the transitive closure of checks and tests whose inputs changed since the last verified state (`0` on a verified merge-tree hit).
- **`T_span(r)`** — critical-path span on pool `r`: the single longest unsplittable test, compilation unit, or environment setup step. No shard count beats `T_span`.
- **`P_eff(r)` and `w_eff(r)`** — effective free concurrent runner slots in pool `r` (`sum(floor(allocatable_i / task_reservation))` minus concurrent workloads) and effective intra-slot worker parallelism (`w_eff` degrades when host CPUs are oversubscribed).

Two secondary laws govern sharding and queueing:

- **Bulk-arrival wave cliff vs steady-state queueing:** For a single run offering `N = |matrix_axes| * k + |siblings|` concurrent jobs onto `P_eff` free slots (`D^[N]/D/c`), queue wait jumps by whole wave durations: `T_queue ≈ (ceil(N / P_eff) - 1) * T_shard` (zero while `N <= P_eff`, one full shard duration once `N > P_eff`). Across concurrent PRs (`M^[N]/G/c`), keep steady-state utilization `ρ = λ * E[S] / c < 1` with headroom.
- **Shard knee (`k*`):** Each shard pays fixed setup `c_setup` (and fanout adds fan-out + fan-in gate latency `c_hop`), so `T(k) ≈ c_hop + c_setup + T_slot / k` bounded below by `T_span`, where `T_slot = T_work_min / w_eff` is single-slot wall time. Fanout beats 1-hop inline only when `T_slot > (k / (k - 1)) * (c_hop + c_setup)` (e.g., `> 2 * (c_hop + c_setup)` for `k = 2`), and stops paying once `T_slot / k <= max(T_span, budget)`.

Separate three measured clocks on real standalone PR and push runs — **queue wait** (`started_at - created_at`), **job wall clock** (`completed_at - started_at`), and **critical path** (`max(completed_at) - run_created_at`) — then diagnose the gap `T_actual - T_floor`:

| Dominant gap term | What it proves | Primary lever |
| --- | --- | --- |
| `T_queue >> T_dispatch` | Wave overflow (`N > P_eff`), multi-axis matrix burst, or stranded node capacity | Allocatable bin-packing, matrix-aware concurrency ceiling (Section 3) |
| `T_setup >> c_min` | Multi-hop handoffs, archive cache I/O, or per-shard duplicate work | Hop elimination (Section 2), static dedup & host caches (Sections 4–5) |
| `T_span` dominates | Monolithic build, unsplit mega-test, or repeated stateful setup | Node expansion (Section 4), incremental builds & env stamps (Section 5) |
| `T_work_min / (P_eff * w_eff)` dominates | Running unaffected tests, duplicating portable tests on scarce OS, or CPU oversubscription | Affected selection, cross-OS peer complement, elastic LPT shards (Sections 3–4) |

Stop only when `T_actual` sits within small slack of `T_floor`, or the remaining gap is a measured, proven physical or toolchain bound.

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
- **Sound cross-OS peer complement:** When a scarce OS (macOS, Windows, GPU) runs a superset of portable tests already verified on Linux, subtract the peer's covered set only under two strict invariants: (1) `dirty` **always** includes the current diff (`merge-base..HEAD`) even when recordings are current, so new or edited tests are never dropped or narrowed to stale item IDs; (2) fail closed (`ALL` / full selection) whenever `dirty` touches shared test config, any `conftest.py`, or test helpers, or whenever a lagging peer stamp crosses non-test source edits (which can shift transitive dependencies unless subtracting only the peer's live selected targets for this run). For unchanged files, drop files where `local <= peer` and narrow unchanged mixed files to scarce-OS-only item IDs.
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
