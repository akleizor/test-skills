# CI/CD pipeline optimization

Push standalone CI wall clock (`pull_request` and `push: main`) to the physical hardware floor without weakening security, live-data, or contract checks.

## 1. Measure standalone critical path first

Separate three clocks before editing any workflow:

- **Queue wait** (`started_at - created_at`) — runner pool capacity or concurrency cap, not job speed.
- **Job wall clock** (`completed_at - started_at`) — actual execution on hardware.
- **Critical path** (`max(completed_at) - run_created_at`) — the slowest chain of dependent jobs (`plan -> heaviest job -> gate`).

Apply Amdahl's law: optimize only the slowest step on the critical path. Measure every change on real standalone PR and push runs, never from local estimates.

## 2. Eliminate hops before tuning inside a job

Every job boundary adds runner spin-up, checkout, and handoff latency (10–30 s per hop).

| Case | Pattern | Effect |
| --- | --- | --- |
| Identical verified merge tree on `push: main` | **0-hop dedupe:** stamp the verified PR merge-tree SHA; skip re-running when `push: main` matches it | Push finishes in one preflight step |
| Small PR or docs-only change | **1-hop inline:** run affected checks directly inside `plan`, stamp, and skip the fan-in gate | Avoids fan-out + gate spin-up |
| Multi-job matrix needing compiled binaries | **Zero serial prebuild hop:** never compile-and-upload large test artifacts on one VM before fanning out; launch matrix jobs directly after `plan` with incremental compiler caches | Cuts one full build + transfer hop off the critical path |

Fan out only when parallel speedup exceeds runner spin-up overhead.

## 3. Match workload to hardware and concurrency ceiling

- **Performance-core QoS and soft host affinity:** Run CI jobs at normal/default QoS (never background/efficiency-core tiers on hybrid CPUs). Route native builds and simulator jobs to the fastest idle host with soft affinity so standalone runs land on fast silicon and overflow to secondary hosts only when busy.
- **Platform split:** Move portable stdlib, lint, and unit checks onto cheap Linux pools; path-gate scarce macOS, simulator, or GPU jobs to changed platform files (running full on dispatch or unreadable base).
- **Concurrency ceiling:** Keep peak parallel jobs strictly below the runner pool or hosted tier cap (`peak_jobs <= limit - 1`, e.g., 19/20 on a 20-VM tier) so zero jobs queue behind teardown of an upstream job.

## 4. Balance shards at the right granularity

Filename round-robin fails as soon as one large file or real-clock test dominates a shard.

- **Duration-weighted LPT:** Pack targets across `min(ready_nodes, ceil(total_s / budget_s))` shards using recorded test durations (falling back to file size).
- **Mega-file node expansion:** When a single unchanged test file exceeds `total_weight / shards` and recorded test-item metadata is current, expand that file into test node IDs so its tests spread across shards.
- **Separate real-clock / sleep-bound tests:** Size per-package shard counts so tests with real-time waits or deadline bounds never collide in the same worker bucket.
- **Separate build/typecheck from unit shards:** Keep steps that write shared build directories (e.g., `.svelte-kit/`, `DerivedData`, generated types) serialized in one job so concurrent writers never race, while sharding read-only unit suites across parallel jobs.

## 5. Kill archive-cache I/O

Remote archive caches (`actions/cache` upload/download) often cost 20–50 s per job.

- **Self-hosted runners:** Replace network archive caches with persistent host-local caches cloned via same-filesystem hardlink (`cp -al` on Linux) or copy-on-write preserving symlinks (`cp -cRP` on macOS — `-P` keeps relative symlinks intact). Seed bare local git mirrors via `.git/objects/info/alternates` and move stale run-directory cleanup to an async background subshell.
- **Ephemeral hosted runners:** Lockfile-only cache keys (`go.sum`, `package-lock.json`) miss compiled test/lint objects once a primary key hits. Key incremental compiler caches (`GOCACHE`, `CARGO_TARGET_DIR`) by source + lockfile hashes with prefix `restore-keys` shared across test and lint jobs, and compile multiple test binaries sequentially inside each VM so `GOCACHE` is reused without duplicate cold compiles.

## 6. Non-negotiable guardrails

- Never skip, weaken, or path-exclude security, live-data, or contract suites.
- Keep the final fan-in gate fail-closed (`if: always()`, accepting only `success` and legitimate path-gated `skipped` — never `startup_failure`, `cancelled`, or `continue-on-error: true`).
- Pin third-party actions to full 40-character commit SHAs and set `persist-credentials: false` on checkouts that do not push.
