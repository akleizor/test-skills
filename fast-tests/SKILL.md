---
name: fast-tests
description: "Use when the agent observes slow test runs or slow CI/CD pipelines in this session: multi-minute wall clock, repeated re-runs blocking iteration, tests dominating the inner loop, thousands of subprocess spawns, coverage/instrumentation overhead, or PR/push workflows above their hardware floor. Do not use merely because a test being authored is an integration test or involves sleeps, timeouts, external services, or fixture-heavy setup; writing-tests owns authoring until measured slowness blocks the loop."
---

# Fast Tests

Integration tests are the authoritative signal. When they are slow, **speed up setup** — never replace them with mocks at boundaries you own, weaken assertions, or lower coverage.

## Scope

Use only when measured wall clock blocks the dev inner loop (multi-minute runs, repeated re-runs, heavy fixture/service startup, or thousands of subprocess spawns).

| Out of scope | Owning skill |
| --- | --- |
| Authoring a new test, fixture, or double; merging/deleting tests | `writing-tests` |
| Red-green TDD sequence | `superpowers:test-driven-development` |

## Profile-first decision tree

Always profile before editing. Measure which *phase* (setup, teardown, or body) dominates:

- **Python:** `pytest --durations=20` (deeper: `pytest-profiling` or `py-spy`)
- **JVM:** Gradle `--profile` or `mvn test -Dsurefire.reportFormat=brief`
- **.NET:** `dotnet test --logger "console;verbosity=detailed"`

Pick the branch that matches the measured bottleneck:

1. **Setup / fixtures >40% of wall clock (migrations, container boot, DI wiring)** → amortize setup across tests via session/module-scoped fixtures (`@BeforeAll` / `ICollectionFixture`), **never mutating shared state across tests** — isolate each test with a per-test rolled-back transaction, truncate-between-tests cleanup, or copy (`yield` cleanup in `conftest.py`). See `references/shared-fixtures.md`; for daemons/browsers/emulators outliving a class, see `references/persistent-environments.md`.
2. **Cold-start downloads or first-run compilation (model weights, caches, JIT, emulator boot)** → prime the cache at the environment level before tests run (CI cache, pre-baked image, warm venv). See `references/pre-warming.md`.
3. **Sequential runs with low CPU utilization and isolated state** → enable parallel workers (`pytest-xdist`, Gradle parallel, xUnit collections) after auditing for shared mutable singletons or ambient env vars. See `references/parallelism.md`.
4. **A handful of slow tests (`sleep()`, long network timeouts, polling loops)** → replace sleeps with event/signal waits or mock at the real external boundary (socket, OS timer), never an owned internal bus. See `references/pitfalls.md`.
5. **Tests slow down or flake as the run progresses (leaked daemons, port conflicts, growing RAM)** → kill leaked process trees on teardown (Unix process groups / ppid walk; Windows job objects). See `references/process-cleanup.md`.
6. **Mixed fast and slow tests blocking the inner loop** → tier by *measured* wall clock (e.g., 500 ms threshold), never by unit-vs-integration label. **Tiering means "run less often in the inner loop", never "skip" or "omit"** — correct "skip in dev" framing; coverage stays 100%, fast tier runs on every edit, and the full suite still runs pre-commit, in CI, and before claiming done. See `references/tiering.md`.
7. **Subprocess spawn volume dominating (hundreds/thousands of short-lived CLI/git/compiler calls, workers I/O-blocked)** → instrument the subprocess chokepoint to attribute `(argv, cwd, stack)`. First eliminate redundant production spawns (speeds production too); then consider a **verified fake** backed by a parametrized contract suite against both real and fake — never swap in a different in-process library reimplementation. Guard the win by asserting on deterministic spawn counts. See `references/verified-fakes.md`.
8. **Redundant tests repeating the same path, act, or setup** → folding or deleting redundant tests is a sanctioned lever (distinct from skipping tests, weakening assertions, or lowering coverage); hand off to `writing-tests` to execute its proof steps (coverage unchanged, surviving case red when guarded line breaks, regression guards kept by name). Keep one pass/fail signal per parametrized case id; delete only incidental mock-call tests (retain observable call contracts); reusing a worker across cases requires supported multi-request semantics, per-case state reset, and cleanup while preserving any fresh-process contract. Note: folding N functions into N parametrize cases preserves N item executions and per-item fixture setup — runtime drops only when repeated acts, amortized setups, or spawns are eliminated.
9. **Slow job pinned to scarce hardware (macOS, GPU) while most checks only need stdlib** → split portable stdlib checks onto the cheap Linux pool, build remaining platform checks in parallel, guard the split in the suite, and path-gate the pinned job on changed files (running full on dispatch or unreadable base).
10. **CI/CD pipeline wall clock above its hardware floor (multi-hop jobs, archive-cache I/O, uneven shards, runner queueing)** → profile standalone critical path (`queue wait` vs `job wall clock` vs step timings), eliminate hops (`0-hop` green-tree dedupe on push, `1-hop` inline for small PRs, no serial prebuild hop), run CI on performance-core QoS with soft fast-host affinity and `peak_jobs <= limit - 1`, pack shards by duration-weighted LPT with mega-file node expansion and sleep-test separation, and replace remote archive caches with host-local CoW/hardlink caches (`cp -al` / `cp -cRP`) or source-hashed incremental compiler caches (`GOCACHE`). Keep security/contract suites intact and the fan-in gate fail-closed. See `references/ci-pipeline.md`.

**Instrumentation swaps (coverage tracer, profiler):** A/B the semantic output (line-by-line coverage diff) as well as wall clock before flipping anything a gate reads.

If none of these fits because production code tangles a slow dependency directly into logic, refactor production code so the dependency is injectable — never exclude tests or fake the verify.

## References

- `references/profiling.md` — per-language profilers and phase cues.
- `references/parallelism.md` — xdist, Gradle parallel, xUnit collections, hybrid CPU sizing.
- `references/shared-fixtures.md` — amortizing fixture setup safely.
- `references/persistent-environments.md` — coordinating shared daemons, browsers, and emulators.
- `references/pre-warming.md` — environment-level cache priming.
- `references/process-cleanup.md` — tearing down leaked child process trees.
- `references/tiering.md` — wall-clock tiering configuration.
- `references/pitfalls.md` — sleep, timeout, round-trip, and durable-storage anti-patterns.
- `references/verified-fakes.md` — contract suites, payoff-floor measurement, and spawn-count guards.
- `references/ci-pipeline.md` — hardware-limit CI/CD pipelines: hop elimination, LPT sharding, caches, concurrency ceilings, fail-closed gates.
