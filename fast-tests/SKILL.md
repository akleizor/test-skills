---
name: fast-tests
description: "Use when the agent observes slow test runs or slow CI/CD pipelines in this session: multi-minute wall clock, repeated re-runs blocking iteration, tests dominating the inner loop, thousands of subprocess spawns, coverage/instrumentation overhead, or PR/push workflows above their hardware floor. Do not use merely because a test being authored is an integration test or involves sleeps, timeouts, external services, or fixture-heavy setup; writing-tests owns authoring until measured slowness blocks the loop."
---

# Fast Tests

Integration tests are the authoritative signal. When they are slow, **speed up setup** — never replace them with mocks at boundaries you own, weaken assertions, or lower coverage.

## Scope

Use when measured wall clock blocks the dev inner loop or holds a CI/CD pipeline above its hardware floor.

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
6. **Mixed fast and slow tests blocking the inner loop** → tier by *measured* wall clock (never unit-vs-integration label); run the fast tier on edits and the full suite pre-commit, in CI, and before claiming done — never skip or omit tests. See `references/tiering.md`.
7. **Subprocess spawn volume dominating (hundreds/thousands of short-lived CLI/git/compiler calls, workers I/O-blocked)** → instrument the subprocess chokepoint to attribute `(argv, cwd, stack)`. First eliminate redundant production spawns (speeds production too); then consider a **verified fake** backed by a parametrized contract suite against both real and fake — never swap in a different in-process library reimplementation. Guard the win by asserting on deterministic spawn counts. See `references/verified-fakes.md`.
8. **Redundant tests repeating the same path, act, or setup** → folding or deleting redundant tests is a sanctioned lever (distinct from skipping tests or lowering coverage); hand off to `writing-tests` to execute its consolidation and proof steps. Note: folding N functions into N parametrize cases saves time only when repeated acts, setups, or spawns are eliminated.
9. **CI/CD pipeline wall clock above its hardware floor (multi-hop jobs, scarce-hardware pins, archive-cache I/O, uneven shards, runner queueing)** → compute the DAG work–span lower bound (`T_floor = max(T_span_DAG, max_r(T_work_min(r) / (P_eff(r) * w_eff(r))))`), separate observed makespan, queue wait, and job wall clock, and attack the dominant gap term. Use the portable core in `references/ci-pipeline.md`: generic JSON TIA contract, elastic duration-weighted shards, 0/1/2-hop scoped green stamps, merge-queue landing and post-submit rollback/bisect, fail-closed fan-in, hermeticity and content-addressed caches, per-test flake quarantine, and cost/burst contention. Then apply a deployment recipe: ephemeral cloud VM + remote CAS, or self-hosted Nomad/testmon/macOS simulators (see `references/pre-warming.md` for runner caches).

**Instrumentation swaps (coverage tracer, profiler):** A/B the semantic output (line-by-line coverage diff) as well as wall clock before flipping anything a gate reads.

If none of these fits because production code tangles a slow dependency directly into logic, refactor production code so the dependency is injectable — never exclude tests or fake the verify.

## References

Relative paths below assume the full installed skill. Only `references/ci-pipeline.md` is mirrored in this repository; the other nine files ship in the upstream `akleizor/test-skills` package at pinned commit `553315b5203033c9595ef07a8d1e740e49bd71d7`: https://github.com/akleizor/test-skills/tree/553315b5203033c9595ef07a8d1e740e49bd71d7/fast-tests/references.

- `references/profiling.md` — per-language profilers and phase cues.
- `references/parallelism.md` — xdist, Gradle parallel, xUnit collections, hybrid CPU sizing.
- `references/shared-fixtures.md` — amortizing fixture setup safely.
- `references/persistent-environments.md` — coordinating shared daemons, browsers, and emulators.
- `references/pre-warming.md` — environment-level cache priming.
- `references/process-cleanup.md` — tearing down leaked child process trees.
- `references/tiering.md` — wall-clock tiering configuration.
- `references/pitfalls.md` — sleep, timeout, round-trip, and durable-storage anti-patterns.
- `references/verified-fakes.md` — contract suites, payoff-floor measurement, and spawn-count guards.
- `references/ci-pipeline.md` — portable core (DAG work–span bound, three clocks, cost/burst contention, generic JSON TIA + elastic LPT shards, 0/1/2-hop scoped stamps, merge queue + post-submit bisect, fail-closed fan-in, hermeticity/CAS, per-test flake quarantine) and deployment recipes (ephemeral cloud VM + remote CAS; self-hosted Nomad/testmon/macOS sims).
