# Pitfalls and time

Everything a test cannot control, ordered by how often it bites. The through-line is
the core principle: **remove the dependency, do not enlarge the number.**

Each shape below: what it looks like, what it cost somewhere real, the remedy, and
whether a machine can catch it. Detector designs are in
`references/coverage-and-lifecycle.md`, Machine detection.

## The five time shapes

The first three touch the real clock. The fourth fakes the clock correctly and couples
to it anyway. The fifth does not assert on time at all, which is exactly why the guards
written for the first three walk past it.

### Shape 1: the stopwatch

```python
# WRONG
start = time.monotonic()
wait_with_kick(0.2)
assert time.monotonic() - start >= 0.18
```

The assertion is about the machine's scheduler, not about the code. It passes on an
idle laptop and fails in a loaded job.

```python
# RIGHT - assert the documented contract directly, and instantly
assert mock_sleep.call_args_list == [call(0.5), call(0.5)]
```

Mocking `sleep` and asserting on the call pattern is strictly stronger than the elapsed
measurement: it verifies "polls every 0.5 seconds", which is what the docstring
promises and what the stopwatch could only approximate.

### Shape 2: a tolerance on a clock-derived value

```python
# WRONG - and the subtle one. No sleep, no real timing intent.
mock_wait.assert_called_once_with(pytest.approx(5.0, abs=0.01))
```

This test asserts on the argument passed to a **mocked** function, so it looks
deterministic. It is not: the production code stamps `monotonic() + 5` in one place and
computes `deadline - monotonic()` in another, so the value is structurally "5.0 minus
however long the intervening work took". A real occurrence of this drifted from 10 ms
to 67 ms under load, failed in four separate jobs inside a 25-minute window, and
blocked every pull request that merely contained the file.

The author had already noticed the drift and answered it with a 10 ms tolerance. **A
tolerance is not a fix for a value you do not control.** Widening `abs=` only makes the
flake rarer. Inject the clock so the stamp and the read come from the same fake and the
value is exactly 5.0.

### Shape 3: the upper-bound stopwatch

```python
# WRONG - proving an early return by timing it
start = time.monotonic()
wait_with_kick(30)
assert time.monotonic() - start < 2.0
```

Assert that the early return happened (the state it produced, the call it skipped), not
how quickly.

### Shape 4: a fake clock driven by read count

No real time anywhere, and still wrong.

```python
# WRONG - the fake decides by counting how many times it was read
reads = {"count": 0}

def fake_clock():
    reads["count"] += 1
    return 1901.0 if reads["count"] <= 4 else 2000.0
```

```python
# RIGHT - the fake models time causally: sleeping is what advances it
state = {"waited": False}

def fake_clock():
    return 2000.0 if state["waited"] else 1901.0

def fake_sleep(_seconds):
    state["waited"] = True
```

`count <= 4` encodes an assumption about the implementation's internal clock-read
pattern. It is implementation coupling in a clock costume.

**Why it is worse than a flake.** When a lock in the code under test started reading
the clock one extra time, every ordinal downstream shifted. "Call 5 is the deadline
check" quietly became false, and the test kept passing while no longer exercising the
deadline-expired branch it was written for. No failure, no error, no signal. Only a
strict 100 percent coverage floor caught it, and the summary line still rounded to
100.00 percent. A state-driven fake is immune: it never asks *how many times*, only
*what has happened yet*.

This shape is the known detection gap. Telling a counter that feeds a fake clock apart
from a legitimate call-counted `side_effect` list is semantic, not syntactic, so it
stays a review-time concern.

### Shape 5: a literal kill bound on a real process

```python
# WRONG - all three variants, all invented by the test author
run_captured(command, timeout=10.0)
_run(command, timeout=15)
# ... and a 20-second bound around a test that waits out real 2-second expiries
```

Not an assertion, so no wall-clock assertion guard sees it. Under a loaded runner
(load average in the tens on a shared box is ordinary) a healthy run dies with a
process-timeout error, the job goes red for a reason unrelated to the change, and CI is
re-run in full.

The remedy is ordered; take the first step that applies:

1. **Remove the spawn when process semantics are not the contract.** Expose pure logic
   through a callable production seam and test it directly. Keep a real-process test
   when exit behavior, output, signals, environment, encoding, or interpreter startup
   is the behavior under test; an in-process execution is not equivalent for those.
2. **If the subject genuinely is a script or an external binary**, tier the test by
   measured duration and reliability, and take the bound from one shared test-side
   helper. The author never picks a number.
3. **If the test must observe timeout handling**, fake the timeout's outcome (raise the
   timeout exception, or return the exit status a timed-out process returns) instead of
   waiting for a real expiry.

**Two manufacturing causes.** An API whose `timeout` parameter is *required* forces a
literal at every call site, which is how dozens of unrelated arbitrary bounds
accumulate; give the wrapper a default from the shared helper. And a global per-test cap
is itself a wall-clock bound, so size it as a hang detector (generous,
environment-overridable, never tuned to a test's typical duration), never as a
performance assertion.

## Per-language clock injection

| Language | Tool |
| --- | --- |
| Python | `time-machine` (patches at the C layer once; roughly 100x faster than scanning every module import, and the gap grows with project size; note it avoids mocking `monotonic` / `perf_counter` by default). `freezegun` / `pytest-freezer` also work (both freeze `monotonic` and `perf_counter` as well), but patch at the Python import layer. |
| JavaScript / TypeScript | `vi.useFakeTimers()` (vitest), `jest.useFakeTimers()` |
| .NET | `TimeProvider` plus `FakeTimeProvider`, first-party since .NET 8 |
| Java | Inject `java.time.Clock`; `Clock.fixed(...)` in tests |
| Go | Inject a clock interface, or `testing/synctest` |

Design principle: **do not call the clock, be given the clock.** Current time is a
dependency like any other.

For genuinely asynchronous waits, poll a condition with a timeout; never a fixed sleep.
Fixed sleeps are the "async wait" anti-pattern, the most-cited root cause in the
standard flaky-test taxonomy.

The one exception to all of the above: an explicitly marked benchmark, with a generous
tolerance, that is not part of the per-change gate.

## Process cleanup

Tests that spawn processes must clean them up, including grandchildren.
`Process.Start(...)` followed by a naive `Kill()` is not enough on modern Windows
(launcher indirection) or Unix (process groups). The pattern: snapshot existing PIDs by
name before launch, then kill anything new on teardown.

### Windows / .NET cleanup

The validated snapshot-then-kill-tree pattern:

```csharp
HashSet<int> existingPids = Process.GetProcessesByName("notepad")
    .Select(p => p.Id).ToHashSet();

Process launcher = Process.Start(...);
try {
    // ... test body ...
} finally {
    foreach (Process candidate in Process.GetProcessesByName("notepad")) {
        if (existingPids.Contains(candidate.Id)) {
            candidate.Dispose();
            continue;
        }
        try { candidate.Kill(entireProcessTree: true); candidate.WaitForExit(2000); }
        catch { /* best-effort */ }
        finally { candidate.Dispose(); }
    }
}
```

Why: `Process.Start("notepad.exe")` on Windows 11 returns a launcher that exits
immediately; `CloseMainWindow` / `Kill` on the returned handle is a no-op against the
actual UI process. Snapshot-then-kill-new catches the real process.

Use `entireProcessTree: true` (`.NET 5+`) to kill grandchildren. On older runtimes, walk
children manually via `ManagementObjectSearcher` and `Win32_Process.ParentProcessId`.

### Unix / Python cleanup

Equivalent for `subprocess.Popen` on Linux/macOS: track the spawned PID and kill its
process group.

```python
import os
import signal
import subprocess

proc = subprocess.Popen(
    [...],
    start_new_session=True,  # Linux: setsid(); macOS: same effect
)
try:
    # ... test body ...
finally:
    try:
        os.killpg(os.getpgid(proc.pid), signal.SIGTERM)
        proc.wait(timeout=2)
    except (ProcessLookupError, subprocess.TimeoutExpired):
        os.killpg(os.getpgid(proc.pid), signal.SIGKILL)
```

The portable case (cross-platform): use `psutil` with `children(recursive=True)` for a
process-tree walk that works on Windows, Linux, and macOS.

```python
import psutil

parent = psutil.Process(proc.pid)
for child in parent.children(recursive=True):
    child.terminate()
gone, alive = psutil.wait_procs(parent.children(), timeout=2)
for survivor in alive:
    survivor.kill()
parent.terminate()
```

### JVM cleanup

`ProcessBuilder` + `Process.destroyForcibly()` doesn't kill grandchildren on most
platforms. Use `ProcessHandle.descendants()` (Java 9+) to walk the tree:

```java
Process proc = new ProcessBuilder("some-cmd").start();
try {
    // ... test body ...
} finally {
    proc.descendants().forEach(ProcessHandle::destroyForcibly);
    proc.destroyForcibly();
    proc.waitFor(2, TimeUnit.SECONDS);
}
```

Zombie-process risk: if tests don't `waitFor()` after kill, processes may linger as
`<defunct>` until the test runner exits. A suite with many leaked zombies accumulates
file-descriptor pressure that manifests as port-binding failures late in the run - the
symptom looks like flakiness, not a process leak.

## Real processes, sockets, devices, and homes

Same principle, different resource.

### Inject bytes at the chokepoint

When a test reaches for a privileged or live resource but the resource's only job is to
hand bytes to logic you want to cover, do not take the resource. Find the single wrapper
where operating-system bytes enter the unit under test and inject synthetic,
correctly-shaped buffers there.

A real case: a filesystem-journal parser's coverage depended on opening a live raw
volume handle, which needs administrator rights and an interactive elevation prompt, and
on parsing an entire drive. Every byte entered through one wrapper. Adding a
data-injection hook beside the failure-injection hook already there let the parsing logic
chew synthetic buffers built from the documented structure layout: coverage went from
80 percent to 100 percent line and branch, with no elevation, running in continuous
integration.

Keep at least one live test per distinct platform contract as ground truth that the
synthetic layout still matches reality. Put it in the tier chosen from its measured
duration and reliability. Coverage green on fakes is not the same as matching the real
system. The genuinely irreducible lines (the real syscall fall-through itself) belong
to those live tests and are not a coverage gap.

**The same rule covers ambient environment checks, not just byte-feeding resources.** A
production guard that consults real process identity (an elevation check, an "am I
interactive" check) lets tests fall through into paths that need a desktop; on a
headless runner that means an unbounded wait and a hung suite. Make the guard injectable
and pass a deterministic fake. Never let a test's behavior branch on the host's ambient
state.

### Verify the network is actually mocked

Patching one seam while the code calls another leaves real traffic, silently. In one
measured suite, roughly 60 patch decorators named `runner.post_to_discord` while the
live path ran `checkin -> notify -> post_to_discord`, a different seam. The test config
carried a real, resolvable hostname, so every affected test did real DNS, TCP, and TLS:
**29.5 seconds of a 61-second file, 48 percent of its wall clock**, verifying nothing.
User CPU barely moved between the two arms, confirming it was pure blocking wait.

It was also a latent outage amplifier: at a 5-second per-request timeout, an unreachable
host would have cost up to 820 seconds in that one file, against a job ceiling of 1800.

The durable fix is not more patches, it is a **fail-closed guard**: an autouse fixture
that makes any real socket connection raise. Then a missed seam is a loud error naming
the call site, not a slow green run.

### Never resolve a real home directory

Continuous integration is exactly where this is not caught, because its home directory
is disposable. The damage lands on a developer's machine, silently, and is noticed days
later.

A real case: a feature gained a *second* home-resolved configuration path. The existing
tests patched the first resolver but not the new one, so running the suite rewrote the
developer's live agent configuration to point at a temporary directory. It shipped green.

Rules:

- Patch **the resolver function**, not `expanduser` globally. Monkeypatching
  `Path.expanduser` or `Path.stat` wholesale breaks the test framework's own traceback
  machinery.
- Prefer an autouse fixture, so a test added later inherits the isolation instead of
  re-opening the hole.
- When a feature gains a *second* home-resolved path, grep for the tests patching the
  first and extend them. A partially patched test is more dangerous than an unpatched
  one, because it looks isolated.
- Verify by size and modification time on the real file before and after one suite run,
  not by reading it.
- Reviewing a diff: any new home resolution in production code is a prompt to ask "what
  patches this in tests?"

### Test doubles must refuse what they do not model

A double that returns a plausible-but-different answer for unmodeled input turns into an
unbounded reimplementation of the real system. A real case: an in-memory stand-in for a
version-control layer tried to reimplement the real tool's path-matching grammar, and two
separate pull requests each burned four to five review rounds chasing a fresh divergence
in the same surface, because "make the fake match a little better" has no finish line.

The fix was to narrow the contract, not deepen it: model only the ordinary cases that
real call sites actually pass, and raise a specific named error on everything else. That
deleted about 166 lines of translator, kept every real-backend assertion passing, and
gave reviewers a stable contract to check against.

When a double keeps taking findings of the shape "the fake disagrees with the real
system on input X", first check whether input class X is even reachable from a real
production call site. If it is not, make the double raise on it. If it is, the behavior
belongs in a real-backend contract test, not grafted onto the fake as one more case.

## Coupled to implementation detail

**Shape.** The test asserts on *how* the code worked rather than *what* it did: a call
count, a synchronous-versus-threaded execution order, a clock-read ordinal, a fixture
that pins an internal field.

**What it cost.** Three tests in one session, all green beforehand, all coupled:

| Coupled to | Broke when | How it surfaced |
| --- | --- | --- |
| `reader.call_count == 2`, implying a synchronous refetch | the refetch moved to a background thread | deterministic failure; the thread was never scheduled before the assertion |
| a fixture with a fixed timestamp and no injected collaborator | the code under test gained the ability to fetch | the suite started making **real requests to live providers** on every run |
| a fake clock selecting by read ordinal | an extra clock read was added elsewhere | test kept passing while silently ceasing to exercise its branch |

The third is the dangerous one: it did not fail. Coverage still *displayed* 100.00
percent; only a strict 100 percent floor caught the single missed line. A test that
stops testing anything while staying green is worse than one that breaks, because
nothing tells you.

The second is the expensive one: it turned a unit suite into a live-traffic generator
against an endpoint that was already rate limiting.

**Remedy.** Assert on the observable outcome, not on the number of calls that produced
it, unless the call pattern *is* the contract (a documented poll interval, an
idempotence guarantee, a "called at most once" requirement). Any test that constructs a
cache or database fixture must inject its collaborator: if it *can* reach the network
when the implementation changes, eventually it will. When a change makes a test fail,
decide whether it was testing behavior or mechanism before "fixing" it; loosening the
assertion is usually the wrong move, and the fix is to re-anchor on behavior.

**Detectable?** Weakly. `call_count` assertions are greppable but frequently
legitimate, so a detector is advisory at best. Review-time concern.

## Passing for the wrong reason

### The mock fakes the verify

The test mocks a boundary the project owns (its own service layer, its own repository,
its own module interface), so the assertion is satisfied by the mock's configuration
rather than by the product working. This is the deepest anti-pattern in speed work: you
write `when(mockRepo.find(...)).thenReturn(...)` for a repository you own and control;
the mock says the test passes, the real repository says the product doesn't.

Mock at OS / third-party / hardware boundaries only. The one sanctioned exception is a
**verified fake** of an owned seam, and the load-bearing part is a contract suite that
runs the same parametrized tests against both the real implementation and the fake.
Without the contract suite the fake is just a mock that fakes the verify. The right
move is to persist real data to a real (possibly in-process) database, or factor the
dependency at a genuine external boundary.

### A stale patch target

The patch lands on a seam the code no longer uses. Covered under "Verify the network is
actually mocked" above; the general form is broader than networking: any patch target
named by string can go stale while the test keeps passing. Make the double raise on
unmodeled input and assert it was actually exercised, so a stale patch target is loud.

### The vacuous test

A long exploratory block ending in an assertion that cannot fail. A real case: an
implementer committed two test methods of 72 and 77 lines, each a
stream-of-consciousness narrative about which paths could not be reached headless, each
ending in `Assert.True(true, "<excuse comment>")`. Both compiled, both passed, both
contributed a green tick and asserted nothing. The working test was the sibling method
right after them. Deleting both held coverage at 100 percent, proving they contributed
nothing.

**Remedy.** For the mock-fakes-verify shape: mock only genuine external boundaries, or
build the contract suite. For the stale patch: make the double raise on unmodeled input
and assert it was actually exercised. For the vacuous test: delete and re-verify. If
coverage *drops* on deletion, the no-op was accidentally covering something through its
setup, so write a real assertion rather than restoring the no-op. Coverage is no
defense here: a test ending in a vacuous assertion does not advance coverage at all.

**Detectable?** Partly. The vacuous shape is trivially detectable by pattern (an
assertion on a literal truth, in any language). The other two are semantic.

**A note on delegated work.** When an implementing agent's completion message mentions
"iterative exploration", "long commentary block", "a wart", or "a reviewer will likely
flag this", that is the agent telling you it knowingly left debugging-as-test in the
diff. Bounce it for cleanup before spending a review round.

## Shared state and cross-worker races

**Shape.** Tests pass serially and fail, or lose coverage, under a parallel runner; or a
test's outcome depends on which tests ran before it in the same worker. Serializing
them with `[Collection(..., DisableParallelization = true)]` or `pytest -p no:xdist` is
a symptom, not a cure: removing the serialization constraint must not cause intermittent
failures. Fix the isolation (thread-local state, dependency injection, explicit fixture
scope); serialization is a temporary quarantine while you find the leak, not a permanent
fix.

**What it cost.** A 100 percent line-coverage gate began failing intermittently, each
run reporting a different small set of uncovered lines, always in the same one module.
The tests exercising those lines passed every time, and a serial run reported a clean
100 percent. Cause: a package `__init__.py` eagerly imported a heavy submodule, pulling
it into the module table during parallel-worker bootstrap, *ahead of* the coverage tool's
own startup in that worker. Coverage then cached a do-not-trace decision for the file.
The module still ran; coverage simply was not watching it in that worker. Sibling modules
in the same directory, imported later, traced fine, which is what made it look impossible.

**Remedy.** Defer the import (resolve those names through a module-level attribute hook,
keeping a type-checking-only import so static analysis still resolves them), and pin the
invariant with a test asserting the submodule is absent from the module table after
importing the package. Red-prove that test by restoring the eager import.

Do **not** fix it by lowering the gate, adding a coverage pragma, excluding the file, or
dropping parallelism. The lines were genuinely covered; the measurement is what broke.

Related shapes in the same family: raw assignment into the module table leaking across a
whole session; a global environment variable set by one test and observed by another
that expected its absence; a singleton or in-process cache surviving between tests.

**Diagnostic order that actually worked.** Establish the baseline flake rate before
theorizing (run the gate five or more times on the commit *before* the suspect change;
one or two green runs prove nothing about a flake that is already green four runs in
five). Then inspect the measurement tool's own state rather than the test.

**Detectable?** Partly. A module-level mutation of the module table inside a test file is
a syntactic pattern. The eager-facade shape is best pinned by a project-specific
invariant test rather than a general detector.

## Expensive setup repeated per test

**Shape.** Every test rebuilds something that could be built once and copied, or built
once per session.

**What it cost.** In one profiled suite, measured rather than guessed:

| Cost center | Measured | Fix |
| --- | --- | --- |
| Full schema initialization per test (28 tables, 61 indexes, 73 migrations) | 725 calls across 1,003 tests, about 13.9 ms of processor time each | session-scoped migrated template, copied per test |
| A journal-mode pragma on every connection | 0.778 ms versus 0.049 ms for a bare connect, **15.9x**, about 11.7 connects per test | cache the decision per path, issue the pragma once per process |
| Full application construction per test | 139 calls in one file, 11.55 s of that file's 21.48 s, **53.8 percent** | module-scoped application and client fixture; keep per-test builds only for boot-behavior tests |

The pattern to copy was already in the same suite: a session-scoped repository template
built once (55.84 ms, 9 process spawns) and copied per test at 5.30 ms.

**A measured non-cost worth knowing.** The same profile found 13 autouse fixtures and 14
function-scoped fixtures per test, and the total was 3.3 ms per test, 3.4 percent of the
run. Narrowing them would have been churn for under 1 percent. Fixture *count* is not the
signal; fixture *cost* is, and only a measurement tells them apart.

**Remedy.** Build once, copy per test. Prefer copying a materialized template over
re-running the build, because a copy is cheap and a build is not. Keep the per-test build
for the handful of tests whose subject *is* the build.

**Detectable?** Measurable, not lintable. A per-fixture and per-call cost census is the
instrument; see `references/coverage-and-lifecycle.md`.

## Eager imports taxing collection

**Shape.** A heavy dependency is pulled in at import time by a module that most tests do
not need, so every parallel worker pays it at startup and collection.

**What it cost.** Collection of one 10,820-test suite took 30.5 seconds. Importing the
command-line module cost 967 ms, of which 344 ms was a web framework pulled in
transitively by a module that had nothing to do with the web surface. Only the web
package needed it.

**Remedy.** Defer the import behind a module-level attribute hook. Measure with the
interpreter's import-time flag before and after.

**Detectable?** Measurable. An import-time budget is a viable gate.

## "Intermittent" failures that are deterministic on content

**Shape.** A failure that surfaces "sometimes" against varied inputs is framed as
transient, which licenses a retry that papers over a real bug.

**What it cost.** A review pipeline's error rate was written off as transient after a
single re-run passed. Pushed to run the same input twelve times, it failed eight of
twelve, 67 percent. Not random at all: deterministic on whether the model's response
prose happened to contain triple backticks, which it often did because the change under
review was *about* backtick handling. Once identified as content-conditioned, the bug was
a 30-line parser fix away.

**Remedy.** Whenever you are about to describe a failure as intermittent, transient, or
flaky, run it at least 10 times against the same input first. Above roughly a 5 percent
rate, treat it as deterministic-on-content until proven otherwise. If it truly is
transient (1 in 100), a retry may be right, but the data should justify that conclusion
rather than your prior.

**Detectable?** The re-run discipline is a process rule, not a pattern. But a retry or
flaky marker added without a linked issue reference *is* detectable, and that check
converts the silent retry into a tracked one.

## Tolerances papering over nondeterminism

**Shape.** A tolerance, a retry, a widened bound, or a sleep, added because a value the
test does not control moved.

This is the core principle restated as a pitfall, and it is worth keeping in the
catalogue because it is the shape every other entry degrades into when the remedy feels
expensive. The tell is that you are reasoning about *how much margin is enough*. That
question has no correct answer, because the quantity on the other side is unbounded.
Remove the dependency instead.

**Detectable?** Partly, per family: clock-derived tolerances and process timeout
literals are syntactic; a sleep in a test is syntactic; a retry decorator is syntactic.
A tolerance on a genuinely floating-point computation is legitimate and must not be
flagged.

## Speed-chasing anti-patterns

The patterns below look like wins in the moment and bite later. No language
sub-sections - these apply universally.

### Flakiness masquerading as slowness

A test that occasionally hangs averages to "slow" in the durations report. Don't bump
the timeout - investigate the hang. Cue: the same test shows wide duration variance
across runs (1s one time, 45s the next) in `pytest --durations` or Gradle's test report.
Right move: identify the race or deadlock, fix it, and restore deterministic timing.

### Non-deterministic timeouts

`delay(2000)` "sometimes fires in time" is a design problem, not a timing problem. The
fix is virtual time - coroutines-test's `TestCoroutineScheduler`, `FakeClock` in
Guava/JUnit, or .NET 8+'s `TimeProvider.ManualTimeProvider` - not a longer timeout. Cue:
a test has an explicit `sleep` or `delay` call in the body rather than in a fixture.
Right move: inject the clock, advance it in the test, assert on the outcome. The five
time shapes above cover the full family.

### Tests sharing mutable global state

Serializing them with `[Collection(..., DisableParallelization = true)]` or
`pytest -p no:xdist` is a symptom, not a cure. Cue: removing the serialization
constraint causes intermittent failures. Right move: fix the isolation - thread-local
state, dependency injection, explicit fixture scope. Serialization is a temporary
quarantine while you find the leak, not a permanent fix.

### "I'll add integration tests later"

Retrofit cost compounds. Write integration tests when you write the code, even slow
ones; speed them up as you go using the techniques in this skill. Cue: a PR adds
production code with only unit-level coverage and a comment about "adding integration
tests in a follow-up." That follow-up doesn't ship - the production code changes again
before the integration test is written, and the follow-up is now three times as hard.

### Silent integration-test skip

Skip-when-env-missing (no GPU, no network, no license) is sometimes necessary. But a
silently-skipped integration test that nobody notices is worse than one that fails: the
suite reports green while the coverage is hollow. Cue:
`@pytest.mark.skipif(not GPU, reason="...")` with no CI visibility into the skip count.
Right move: log loud and surface skips in CI summaries. A skip that nobody sees is the
same as a test that doesn't exist.

### Tiering by category instead of wall clock

A 20ms integration test belongs in the fast tier. A 5-second unit test that starts a
subprocess belongs in the slow tier. Cue: the "slow" marker was applied because the test
is an integration test, not because it was measured. Right move: tag by measured
duration. Set a threshold (500ms is a reasonable starting point), measure each test with
`pytest --durations` or the equivalent, assign accordingly. See
`references/coverage-and-lifecycle.md`, Tiering.

### Threshold-lowering to escape a gate

Dropping a coverage threshold, a timeout, or a quality bar to dodge a slow test or a
flaky behavior is changing the test to match the bug. Cue: a PR lowers
`--cov-fail-under`, raises a timeout constant, or adds `[ExcludeFromCodeCoverage]`
without a documented reason. Right move: escalate via `escalate-over-shortcut` and fix
the underlying issue rather than ship the workaround. The gate exists to tell the truth;
weakening it means you're paying to hear less truth.

### Per-element round trips to a browser or service

A scraper or driver test that calls the browser once per cell
(`for td in row.query_selector_all("td"): td.inner_text()`) pays a fixed per-call cost
hundreds of times; on a real statement page that was 22 of a 28 s parse. Read the whole
table in one call (`table.evaluate(...)` returning every row's cell texts) with the same
selectors and `innerText`. It is a production speedup as much as a test one. Profile
with a sampling profiler: the Playwright sync API spends most of each call capturing
`inspect.stack()`.

Related: one browser per worker process, shared by every test, with a fresh context per
test, instead of a browser launch per test or per module.

### A subTest per source line

A lint-style test that walks every line of the code base under
`with self.subTest(...)` creates tens of thousands of subtests; the reporting is the
cost. Collect every offender and assert the list is empty once: the failure message
still names each line.

### Durable-storage settings in test databases

`PRAGMA fullfsync=ON` (or `synchronous=FULL`) flushes the drive cache on every commit,
and that flush is serialized machine-wide, so a parallel suite becomes disk-bound. Keep
production on; let `conftest.py` turn it off through one module constant production
reads. One file went 119 s -> 10 s.
