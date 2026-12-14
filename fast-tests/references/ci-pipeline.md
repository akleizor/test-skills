# CI/CD pipeline optimization

Push standalone CI wall clock (`pull_request` and `push: main`) to the hardware floor without weakening security, live-data, or contract checks.

## 1. Measure standalone critical path first

Separate three clocks before editing any workflow:

- **Queue wait** (`started_at - created_at`) — runner capacity or concurrency cap, not job speed.
- **Job wall clock** (`completed_at - started_at`) — actual execution on hardware.
- **Critical path** (`max(completed_at) - run_created_at`) — slowest chain of dependent jobs (`plan -> heaviest job -> gate`).

Apply Amdahl's law: optimize only the slowest step on the critical path, and verify every change on real standalone PR and push runs.

## 2. Eliminate hops before tuning inside a job

Every job boundary adds runner spin-up, checkout, and handoff latency.

| Case | Pattern | Effect |
| --- | --- | --- |
| Identical verified merge tree on `push: main` | **0-hop dedupe:** stamp the verified PR merge-tree SHA; skip re-running when `push: main` matches it | Push finishes in one preflight step |
| Small PR or docs-only change | **1-hop inline:** run affected checks directly inside `plan`, stamp, and skip the fan-in gate | Avoids fan-out and gate spin-up |
| Multi-job matrix needing compiled binaries | **Zero serial prebuild hop:** launch matrix jobs directly after `plan` with incremental compiler caches instead of compiling and uploading large test artifacts on one VM | Cuts a full build and transfer hop off the critical path |

Fan out only when parallel speedup exceeds runner spin-up overhead.

## 3. Match workload to hardware and concurrency ceiling

- **Performance-core QoS and soft host affinity:** Run CI at normal/default QoS (never background or efficiency-core tiers on hybrid CPUs). Route native builds and simulator jobs to the fastest idle host with soft affinity so standalone runs land on fast silicon and overflow only when busy.
- **Platform split:** Run portable stdlib, lint, and unit checks on cheap Linux pools, guard the split in the suite, and path-gate scarce native/GPU/simulator jobs to changed platform files (running full on dispatch or unreadable base).
- **Concurrency ceiling:** Keep peak parallel jobs strictly below the runner pool or hosted tier cap (`peak_jobs <= limit - 1`) so no job queues behind upstream teardown.

## 4. Balance shards at the right granularity

- **Duration-weighted LPT:** Pack targets across `min(live_slots, ceil(total_s / budget_s))` shards using recorded test durations (falling back to file size), never filename round-robin.
- **Mega-file node expansion:** When an unchanged test file exceeds `total_weight / shards` and recorded item metadata is current, expand it into test node IDs so its tests spread across shards.
- **Separate real-clock / sleep-bound tests:** Size per-package shard counts so tests with real-time waits or deadline bounds never collide in the same worker bucket.
- **Serialize shared-output writers:** Keep steps that mutate a shared build directory serialized in one job so concurrent writers never race, while sharding read-only unit suites in parallel.
- **Single metadata reader:** Have `plan` read test-impact metadata once and pass target lists to shards so every shard does not re-restore the same cache.

## 5. Runner caches

Keep dependency and compiler caches off remote archive round-trips (host-local CoW/hardlink clones on self-hosted runners; source-hashed incremental compiler caches on hosted runners). See `references/pre-warming.md`.

## 6. Non-negotiable guardrails

- Never skip, weaken, or path-exclude security, live-data, or contract suites.
- Keep the fan-in gate fail-closed (`if: always()`, requiring `success` for expected jobs and accepting `skipped` only for legitimate path-gated skips — never `startup_failure`, `cancelled`, or `continue-on-error: true`).
- Enforce workflow hygiene mechanically (`zizmor`, `actionlint`, and repo contract checks) rather than prose alone.
