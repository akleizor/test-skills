---
name: writing-tests
description: "Use when about to write, change, parametrize, or delete a test, fixture, or test double, including an integration test or one involving a real process, socket, external service, real home directory, heavy fixture setup, sleep, or timeout; when asserting on elapsed time, call counts, or clock-read order; when changing a flaky, intermittent, or transient test; when near-duplicate tests differ by one literal; when coverage has just reached the bar and the tests the change added have not been consolidated; or when deciding whether a test may be merged or deleted under a coverage ratchet or test-removal gate. Do not use after measured test slowness is blocking the loop or for a suite-wide performance pass; fast-tests owns those."
---

# Writing Tests

A test is a claim about observable behavior that a machine can re-check deterministically.

**Core rules:**

- **Remove the dependency, do not enlarge the number.** A wider tolerance, longer timeout, retry, or bumped `sleep` hides an uncontrolled dependency. Inject the clock, inject the bytes, run the subject in-process, or fake the outcome you were waiting for.
- **Suite cost is a design output.** Hold coverage while keeping the suite small: follow the authoring order below and run a consolidation pass before declaring done.

## Handoffs

| Situation | Owning skill |
| --- | --- |
| Measured test slowness blocks the inner loop (setup, fixtures, parallelism, tiering) | `fast-tests` |
| Coverage percentage, lint findings, whether you may declare done | `maintaining-full-coverage` |
| Whether a failing test comes before production code | `superpowers:test-driven-development` |
| Confirming the product works after a change | `smoke-test` |
| No honest test is reachable and you are tempted to fake one | `escalate-over-shortcut` |

## Before you write: four questions

1. **What behavior?** Name the observable outcome in one sentence without naming an internal function ("Invalid schema exits 2", not "`validate` called once").
2. **At which seam?** Pick the narrowest public seam where the behavior is observable and the uncontrolled world is excluded. An underscore-prefixed import in a test is a prompt to test through the caller or question why the helper exists.
3. **In which tier?** Tier by measured duration and reliability, not by unit-vs-integration label. Tier by platform too: keep pure logic in standard-library files so its checks run on the cheap Linux pool, and pin only platform-framework checks to scarce hardware (macOS/GPU).
4. **Which existing test is nearest?** Search by behavior, then follow the authoring order below before creating a new function.

## Pitfalls and remedies

Where a repository provides static test linting (e.g., `bin/test-lint`) and a session real-home write guard, the first four shapes below are caught mechanically for Python; in other repositories, languages (including Swift), and subprocesses, enforce them in review (`references/machine-detection.md`). The remaining shapes are semantic and always require review judgment:

| Shape | Remedy |
| --- | --- |
| Stopwatch assertion (`t1 - t0` inside `assert`) | Inject a clock or assert the behavioral outcome directly |
| Clock-derived value inside `approx()` / numeric tolerance | Inject the clock so the expected value is exact |
| Numeric literal `timeout=` on a subprocess call | Remove the spawn, or bind hangs with the suite's shared constant |
| Test writes inside the real OS home directory | Write under `tmp_path` or patch the module's path resolver (never `os.path.expanduser`) |
| Fake clock driven by read count ("calls 1-4 then call 5") | Drive the fake from state; `sleep` advances it |
| Real privileged or live resource where a seam would do | Inject synthetic bytes at the I/O chokepoint; keep a real-process test only for distinct process-level contracts (exit, stdout/stderr, signals, env, encoding) and bound hangs with the suite's shared constant |
| Coupled to implementation detail (incidental `call_count`, sync-vs-thread) | Assert the observable outcome; assert call patterns only when the call itself is the documented contract (cleanup, messaging, polling) |
| Mock fakes the verify (mocks a boundary the project owns) | Mock only genuine external boundaries; owned-seam fakes require a parametrized contract suite against both real and fake |
| Patch applied at a seam the code no longer uses | Make the double raise on unmodeled input so an unused patch fails loudly |
| Shared mutable state / module-level `sys.modules` mutation across parallel workers | Isolate per worker; never mutate global module state at import |
| "Intermittent" failure assumed random | Re-run the exact same input at least 10 times before calling it flaky; link an issue to any retry marker |

## Authoring order and consolidation

Take the first step that applies for any new or uncovered line:

1. **Should the line exist?** If verified internally unreachable (excluding supported external APIs, framework hooks, callbacks, and dynamic dispatch), delete the line and any test written only for it.
2. **Widen the nearest existing test** with one more assertion on the same act.
3. **Add a parametrize case** with an explicit `id` (for bugfixes, include the issue reference: `id="trailing-sep-issue-412"`). A new failing assertion or case watched red-then-green satisfies TDD without adding a function.
4. **Add a new test function** only when the act itself is new.

**Test shape:**

- Use the language's standard test framework and runner (pytest, JUnit, Go `testing`, Swift Testing under SwiftPM) — never a hand-rolled `main` or shell `expect` loop; pin source text in the linter, not `grep` in tests.
- Keep setup in shared builders that build state and never act; keep the act visible in the test body.
- Use property-style tests where the invariant is cheap to state (round-trips, idempotence, ordering).
- Never write a one-line tick test that asserts nothing just to turn coverage green.

**Consolidation pass (before declaring done):**

- Fold same-path tests differing by a literal into one parametrized test (shared assertion template; never branch inside the body or collapse golden/contract values).
- Merge extra outcome assertions for the same act into the existing test (keep one act per test id).
- Drop incidental mock-call assertions or private-helper tests once covered at the caller's seam.
- Prove nothing was lost: touched-module coverage unchanged, breaking the guarded line turns the surviving case red, regression case keeps its issue id, and report net-new functions, cases, and test-line delta.

## References

- `references/pitfall-catalogue.md` — full pitfall catalogue and incidents.
- `references/time-and-processes.md` — clock shapes, real processes, and hang bounds.
- `references/coverage-without-bloat.md` — worked authoring order and consolidation examples.
- `references/suite-lifecycle.md` — cost census, tier budgets, and safe deletion procedure.
- `references/swift.md` — Swift Testing under SwiftPM and Linux/macOS package splits.
- `references/machine-detection.md` — static, runtime, and measurement guard designs.
