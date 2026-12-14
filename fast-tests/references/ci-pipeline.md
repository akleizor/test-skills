# CI/CD pipeline optimization

Push standalone CI wall clock (`pull_request` and `push: main`) toward its theoretical hardware floor without weakening security, live-data, or contract checks.

## 1. Compute the theoretical lower bound before tuning

A pipeline that applies every technique below and still takes 10 minutes is still wrong. Before editing any workflow, bound the minimum achievable wall clock from first principles (Brent's theorem + Amdahl's law):

```text
T_floor = T_hops + max(T_span, T_work_min / P_eff)
```

- **`T_hops`** — irreducible fixed overhead per sequential job boundary (`hops * (dispatch + checkout + env restore)`).
- **`T_work_min`** — information-theoretic minimal work: only the transitive closure of checks and tests whose inputs changed since the last verified state (`0` on a verified merge-tree hit).
- **`T_span`** — critical-path span: the single longest unsplittable test, compilation unit, or environment setup step. No shard count beats `T_span`.
- **`P_eff`** — effective concurrent slots available in one wave (`sum(floor(allocatable_i / task_reservation))` across nodes).

Two secondary laws govern sharding and queueing:

- **Queueing wave cliff (M/G/c):** when offered parallel jobs `N > P_eff`, queue wait jumps by whole wave durations (`ceil(N / P_eff) * T_shard`).
- **Shard knee (`k*`):** each shard pays fixed setup `c_setup`, so `T(k) ≈ c_setup + T_work_min / k` bounded below by `T_span`. Fanout beats inline only when `T_work_min > c_hop + c_setup`, and stops paying once `T_work_min / k <= max(T_span, budget)`.

Separate three measured clocks on real standalone PR and push runs — **queue wait** (`started_at - created_at`), **job wall clock** (`completed_at - started_at`), and **critical path** (`max(completed_at) - run_created_at`) — then diagnose the gap `T_actual - T_floor`:

| Dominant gap term | What it proves | Primary lever |
| --- | --- | --- |
| `T_queue >> T_dispatch` | Wave overflow (`N > P_eff`) or stranded node capacity | Allocatable bin-packing, concurrency ceiling (Section 3) |
| `T_setup >> c_min` | Multi-hop handoffs, archive cache I/O, or per-shard duplicate work | Hop elimination (Section 2), static dedup & host caches (Sections 4–5) |
| `T_span` dominates | Monolithic build, unsplit mega-test, or repeated stateful setup | Node expansion (Section 4), incremental builds & env stamps (Section 5) |
| `T_work_min / P_eff` dominates | Running unaffected tests or duplicating portable tests on scarce OS | Affected selection, cross-OS peer complement, elastic LPT shards (Sections 3–4) |

Stop only when `T_actual` sits within small slack of `T_floor`, or the remaining gap is a measured, proven physical or toolchain bound.

## 2. Eliminate hops before tuning inside a job

Every job boundary adds runner spin-up, checkout, and handoff latency (`T_hops`).

| Case | Pattern | Effect |
| --- | --- | --- |
| Identical verified merge tree on `push: main` | **0-hop dedupe:** stamp the verified PR merge-tree SHA; skip re-running when `push: main` matches it | Push finishes in one preflight step (`T_work_min = 0`) |
| Small PR or docs-only change (`T_work_min <= c_hop + c_setup`) | **1-hop inline:** run affected checks directly inside `plan`, stamp, and skip the fan-in gate | Avoids fan-out and gate spin-up |
| Multi-job matrix needing compiled binaries | **Zero serial prebuild hop:** launch matrix jobs directly after `plan` with incremental compiler caches instead of compiling and uploading large test artifacts on one VM | Cuts a full build and transfer hop off the critical path |

Fan out only when parallel speedup exceeds runner spin-up overhead.

## 3. Match workload to hardware, bin-packing, and cross-OS complement

- **Allocatable bin-packing:** Size runner task reservations against measured `allocatable - reserved` node capacity (`sum(floor(C_i / r))`), not round defaults that strand 40–50% of smaller nodes. Trading minor intra-node CPU sharing to fit a full shard wave inside `P_eff` removes whole-wave queue cliffs at zero hardware cost.
- **Performance-core QoS and soft host affinity:** Run CI at normal/default QoS (never background or efficiency-core tiers on hybrid CPUs). Route native builds and simulator jobs to the fastest idle host with soft affinity so standalone runs land on fast silicon and overflow only when busy.
- **Platform split:** Run portable stdlib, lint, and unit checks on cheap Linux pools, guard the split in the suite, and path-gate scarce native/GPU/simulator jobs to changed platform files (running full on dispatch or unreadable base).
- **Lag-tolerant cross-OS peer complement:** When a scarce OS (macOS, Windows, GPU) runs a superset of portable tests already verified on Linux, subtract the peer's covered set even when the peer recording lags `main`: compute `dirty = changed_since(peer) ∪ changed_since(self)`, fail closed to the full suite if shared fixtures or config changed, keep dirty or unrecorded files whole, drop unchanged peer-covered files, and narrow unchanged mixed files to scarce-OS-only test item IDs.
- **Concurrency ceiling:** Keep peak parallel jobs strictly below the runner pool or hosted tier cap (`peak_jobs <= limit - 1`) so no job queues behind upstream teardown.

## 4. Balance shards and deduplicate per-shard work

- **Duration-weighted elastic LPT:** Pack targets across `min(live_slots, ceil(T_work_min / budget_s))` shards using recorded test durations (falling back to file size), never hardcoded tier counts or filename round-robin.
- **Mega-file node expansion:** When an unchanged test file exceeds `total_weight / shards` and recorded item metadata is current, expand it into test node IDs so its tests spread across shards and lower `T_span`.
- **Once-per-run static checks inside one entrypoint:** Keep a single gate command for local and CI parity, but run repo-wide static checks (lint, import/architecture boundaries, schema checks) once on shard `1/N` (and on local or 1-hop inline runs) via an opt-in skip flag on shards `2/N..N/N`. Short-circuit pre-staged virtualenv sync and binary/browser presence probes before invoking package managers.
- **Separate real-clock / sleep-bound tests:** Size per-package shard counts so tests with real-time waits or deadline bounds never collide in the same worker bucket.
- **Serialize shared-output writers:** Keep steps that mutate a shared build directory serialized in one job so concurrent writers never race, while sharding read-only unit suites in parallel.
- **Single metadata reader:** Have `plan` read test-impact metadata once and pass target lists to shards so every shard does not re-restore the same cache.

## 5. Runner caches, incremental builds, and environment stamps

- **Host-local caches:** Keep dependency and compiler caches off remote archive round-trips (host-local CoW/hardlink clones on self-hosted runners; source-hashed incremental compiler caches on hosted runners). See `references/pre-warming.md`.
- **Incremental compilation on mtime-preserving slots:** When a persistent build workspace syncs ephemeral checkouts via checksum-preserving mirror (`rsync -rc`), compile in **incremental** mode (never whole-module/full-rebuild mode) so unchanged object and module artifacts survive across runs and `T_span` scales with changed files rather than repo size.
- **Content-addressed pure-check memoization:** Memoize pure whole-tree checks (whole-app typecheck, codegen, static schema checks) in a host cache keyed by `(toolchain_version, sha256(inputs))` so unchanged inputs complete in ~0s. Bound disk growth with scheduled eviction.
- **Stateful persistent-environment stamps:** On long-lived emulators, simulators, browsers, or containers, stamp slow idempotent one-time configuration (UI/locale/accessibility settings, seeded schema, daemon warm-up) keyed by instance ID and invalidate the stamp on every erase or recreate path. See `references/persistent-environments.md`.

## 6. Non-negotiable guardrails

- Never skip, weaken, or path-exclude security, live-data, or contract suites.
- Keep the fan-in gate fail-closed (`if: always()`, requiring `success` for expected jobs and accepting `skipped` only for legitimate path-gated skips — never `startup_failure`, `cancelled`, or `continue-on-error: true`).
- Enforce workflow hygiene mechanically (`zizmor`, `actionlint`, and repo contract checks) rather than prose alone.
