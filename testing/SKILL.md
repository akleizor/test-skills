---
name: testing
description: "Use when about to write, change, parametrize, merge, or delete a test, fixture, or test double - including an integration test or one involving a real process, socket, device, external service, real home directory, heavy fixture setup, sleep, or timeout; when asserting on elapsed time, call counts, or clock-read order; when changing a flaky, intermittent, or transient test; when near-duplicate tests differ by one literal; when coverage has reached the bar and added tests are not yet consolidated; under a coverage ratchet or test-removal gate; and when measured test slowness blocks the inner loop or holds a CI/CD pipeline above its hardware floor: multi-minute wall clock, repeated re-runs, thousands of subprocess spawns, coverage or instrumentation overhead, or PR/push workflow queue and makespan. Do not use merely because a test is integration-style or has sleeps, timeouts, or fixtures while the suite is fast, and do not use for a task unrelated to tests."
---

# Testing

A test is a claim about observable behavior that a machine can re-check deterministically. Integration tests are the authoritative signal.

**Core principles:**

- **Remove the dependency, do not enlarge the number.** A wider tolerance, longer timeout, retry, bumped `sleep`, or mock of a boundary you own hides an uncontrolled dependency. Inject the clock, inject the bytes, run the subject in-process, or fake the outcome you were waiting for.
- **Speed up setup, never weaken the verify.** Keep coverage, assertion strength, and real external boundaries intact; never skip tests or replace integration tests with mocks at owned boundaries.
- **Suite cost is a design output.** Hold coverage while keeping the suite small: follow the authoring order, run a consolidation pass before declaring done, tier by measured wall clock, and run a periodic census with a sanctioned deletion procedure.
- **Profile before editing.** Measure which phase (setup, call, teardown) dominates before choosing a lever.

## Before you write: four questions

1. **What behavior?** Name the observable outcome in one sentence without naming an internal function ("Invalid schema exits 2", not "`validate` called once").
2. **At which seam?** Pick the narrowest public seam where the behavior is observable and the uncontrolled world is excluded. An underscore-prefixed import in a test is a prompt to test through the caller or question why the helper exists.
3. **In which tier?** Tier by measured duration and reliability, not by unit-vs-integration label. Tier by platform too: keep pure logic in standard-library files so its checks run on the cheap Linux pool, and pin only platform-framework checks to scarce hardware (macOS/GPU).
4. **Which existing test is nearest?** Search by behavior, then follow the authoring order below before creating a new function.

## Pitfalls and remedies

Where a repository provides static test linting and a session real-home write guard, the first four shapes below are caught mechanically for Python; in other repositories, languages (including Swift), and subprocesses, enforce them in review (`references/coverage-and-lifecycle.md`, Machine detection). The remaining shapes are semantic and require review judgment.

| Shape | Remedy |
| --- | --- |
| Stopwatch assertion (`t1 - t0` inside an assert) | Inject a clock or assert the behavioral outcome directly |
| Clock-derived value inside `approx()` / numeric tolerance | Inject the clock so the expected value is exact |
| Numeric literal `timeout=` on a subprocess call | Remove the spawn, or bind hangs with the suite's shared constant |
| Test writes inside the real OS home directory | Write under `tmp_path` or patch the module's path resolver (never `os.path.expanduser`) |
| Fake clock driven by read count ("calls 1-4 then call 5") | Drive the fake from state; `sleep` advances it |
| Fixed `sleep`/`delay` waiting for expiry or async work | Inject or virtualize the clock (or pass a tiny TTL), advance it, assert the outcome; poll conditions, never fixed sleeps |
| Real privileged or live resource where a seam would do | Inject synthetic bytes at the I/O chokepoint; keep one real-process test per distinct platform contract (exit, stdout/stderr, signals, env, encoding) and bound hangs with the suite's shared constant |
| Coupled to implementation detail (incidental `call_count`, sync-vs-thread, clock-read ordinal) | Assert the observable outcome; assert call patterns only when the call itself is the documented contract (cleanup, messaging, polling) |
| Mock fakes the verify (mocks a boundary the project owns) | Mock only genuine external boundaries; owned-seam fakes require a parametrized contract suite against both real and fake |
| Patch applied at a seam the code no longer uses | Make the double raise on unmodeled input; use a fail-closed socket/process guard so a missed seam fails loudly |
| Shared mutable state / module-level `sys.modules` mutation across parallel workers | Isolate per worker; never mutate global module state at import; fix isolation, not with serialization |
| "Intermittent" failure assumed random | Re-run the exact same input at least 10 times before calling it flaky; link an issue to any retry marker |
| Per-element browser/service round trips | Read the whole table in one call; one browser per worker with a fresh context per test |
| One `subTest` per source line | Collect every offender and assert the list is empty once |
| Durable-storage DB settings (`fullfsync=ON`, `synchronous=FULL`) in tests | Disable via one module constant production reads; set in `conftest.py` |
| Flaky or intermittent hang averaging into "slow", or lower gate to escape | Investigate the race/hang; never lower coverage, timeouts, or quality bars; never delete an authoritative integration test or silently skip it |

## Authoring order and consolidation

Take the first step that applies for any new or uncovered line:

1. **Should the line exist?** If verified internally unreachable (excluding supported external APIs, framework hooks, callbacks, and dynamic dispatch), delete the line and any test written only for it.
2. **Widen the nearest existing test** with one more assertion on the same act.
3. **Add a parametrize case** with an explicit `id` (for bugfixes, include the issue reference: `id="trailing-sep-issue-412"`). A new failing assertion or case watched red-then-green satisfies TDD without adding a function.
4. **Add a new test function** only when the act itself is new.

**Test shape:**

- Use the language's standard test framework and runner (pytest, JUnit, Go `testing`, Swift Testing under SwiftPM) - never a hand-rolled `main` or shell `expect` loop; pin source text in the linter, not `grep` in tests.
- Keep setup in shared builders that build state and never act; keep the act visible in the test body.
- Use property-style tests where the invariant is cheap to state (round-trips, idempotence, ordering).
- Never write a one-line tick test that asserts nothing just to turn coverage green.

**Consolidation pass (before declaring done):**

- Fold same-path tests differing by a literal into one parametrized test (shared assertion template, explicit ids; never branch inside the body or collapse golden/contract values).
- Merge extra outcome assertions for the same act into the existing test (keep one act per test id).
- Drop incidental mock-call assertions or private-helper tests once covered at the caller's seam; retain observable call-contract assertions unless a named surviving assertion guards the same contract.
- Prove nothing was lost: touched-module coverage unchanged at three decimals, breaking the guarded production line turns the surviving case red by id, regression case keeps its issue id and goes red against the original bug, and report net-new functions, cases, and test-line delta.

## Profile first: speeding up slow suites and CI

Always profile before editing; measure which phase dominates:

- **Python:** `pytest --durations=20`; deeper `pyinstrument -m pytest`, `pytest --profile`, `python -X importtime -m pytest --collect-only`, `py-spy`
- **JVM:** `./gradlew test --profile` (HTML report), `--scan`, `--configuration-cache`, JFR, async-profiler
- **.NET:** `dotnet test --logger "console;verbosity=detailed"`, `dotnet-trace`, VSTest `--diag`

Pick the branch that matches the measured bottleneck:

1. **Setup / fixtures >40% of wall clock (migrations, container boot, DI wiring)** -> amortize setup across tests via session/module-scoped fixtures (`@BeforeAll` / `ICollectionFixture`), **never mutating shared state across tests** - isolate each test with a per-test rolled-back transaction, truncate-between-tests cleanup, or copy (`yield` cleanup in `conftest.py`). See `references/fixtures-and-isolation.md`; for daemons/browsers/emulators outliving a class, see its persistent-environments section.
2. **Cold-start downloads or first-run compilation (model weights, caches, JIT, emulator boot)** -> prime the cache at the environment level before tests or parallel fan-out (CI cache, pre-baked image, warm venv, `sdkmanager --install`, `dotnet restore`). See `references/fixtures-and-isolation.md`, Pre-warming.
3. **Sequential runs with low CPU utilization and isolated state** -> enable parallel workers (`pytest-xdist`, Gradle parallel, xUnit collections) after auditing for shared mutable singletons or ambient env vars. See `references/parallelism-and-profiling.md`.
4. **A handful of slow tests (`sleep()`, long network timeouts, polling loops)** -> replace sleeps with event/signal waits or virtual time, or fake at the real external boundary (socket, OS timer), never an owned internal bus. See `references/pitfalls-and-time.md`.
5. **Tests slow down or flake as the run progresses (leaked daemons, port conflicts, growing RAM)** -> kill leaked process trees on teardown (Unix process groups / ppid walk; Windows job objects / snapshot-then-kill-tree). See `references/pitfalls-and-time.md`, Process cleanup.
6. **Mixed fast and slow tests blocking the inner loop** -> tier by *measured* wall clock (never unit-vs-integration label); run the fast tier on edits and the full suite pre-commit, in CI, and before claiming done - never skip or omit tests. See `references/coverage-and-lifecycle.md`, Tiering.
7. **Subprocess spawn volume dominating (hundreds/thousands of short-lived CLI/git/compiler calls, workers I/O-blocked)** -> instrument the subprocess chokepoint to attribute `(argv, cwd, stack)`. First eliminate redundant production spawns (speeds production too); then consider a **verified fake** backed by a parametrized contract suite against both real and fake - never swap in a different in-process library reimplementation. Guard the win by asserting on deterministic spawn counts. See `references/fixtures-and-isolation.md`, Verified fakes.
8. **Redundant tests repeating the same path, act, or setup** -> folding or deleting redundant tests is a sanctioned lever (distinct from skipping tests or lowering coverage); execute the consolidation pass and proof steps above. Folding N functions into N parametrize cases saves time only when repeated acts, setups, or spawns are eliminated.
9. **CI/CD pipeline wall clock above its hardware floor (multi-hop jobs, scarce-hardware pins, archive-cache I/O, uneven shards, runner queueing)** -> compute the DAG work-span lower bound (`T_floor = max(T_span_DAG, max_r(T_work_min(r) / (P_eff(r) * w_eff(r))))`), separate observed makespan, queue wait, and job wall clock, and attack the dominant gap term. Use the portable core in `references/ci-pipeline.md`: generic JSON TIA contract, elastic duration-weighted shards, 0/1/2-hop scoped green stamps, merge-queue landing and post-submit rollback/bisect, fail-closed fan-in, hermeticity and content-addressed caches, per-test flake quarantine, and cost/burst contention. Then apply a deployment recipe (ephemeral cloud VM + remote CAS; self-hosted Nomad/testmon/macOS simulators) and the runner caches in `references/fixtures-and-isolation.md`.

**Instrumentation swaps (coverage tracer, profiler):** A/B the semantic output (line-by-line coverage diff) as well as wall clock before flipping anything a gate reads.

If none of these fits because production code tangles a slow dependency directly into logic, refactor production code so the dependency is injectable - never exclude tests or fake the verify.

## References

- `references/pitfalls-and-time.md` - time shapes, clock injection, process cleanup, real resources/homes, cross-cutting pitfalls and incidents.
- `references/fixtures-and-isolation.md` - shared fixtures, persistent environments, pre-warming, verified fakes.
- `references/parallelism-and-profiling.md` - per-language profilers, parallel runners, hybrid CPU sizing, unittest module cleanups under pytest.
- `references/coverage-and-lifecycle.md` - authoring order, consolidation proof, coverage limits, tiering, census and safe deletion, machine detection.
- `references/swift.md` - Swift Testing under SwiftPM and Linux/macOS package splits.
- `references/ci-pipeline.md` - hardware-floor CI/CD pipeline methodology and deployment recipes.
