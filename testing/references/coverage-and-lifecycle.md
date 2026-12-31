# Coverage and lifecycle

Reaching 100 percent is not the hard part. Reaching it with a suite that stays small,
fast, and meaningful is. The two are in tension only if each uncovered line is answered
with a new test function.

The posture in one line: optimize for cost, hold coverage at 100 percent, report the
count. No cap on the count, because a cap produces omnibus tests.

Coverage gates, removal gates, and a regression guard per fix all push the test count in
one direction. None of them ever removes a test. A suite under good gates is
**monotonic by design**, and the counterweight is deliberate: the authoring order and
consolidation pass in every change, and the census and deletion procedure here for what
accumulated anyway.

## The authoring order

For any new or uncovered line, take the first step that applies.

1. **Should the line exist?** Delete it, and the tests that exist only for it, when
   only a test would reach it (verified internally unreachable; exclude supported
   external APIs/options, framework hooks, callbacks, and dynamic dispatch).
2. **Widen the nearest existing test**: one more assertion, or one more case.
3. **A new case** in a parametrized test.
4. **Only then a new test function.**

### Step 1: production code only tests reach

A 100 percent floor reports code no test reaches. It can never report code that *only*
tests reach, because those tests keep it green. So this check is yours to make, on
every uncovered line and on every line in your diff:

| Shape | Why it survives a coverage gate | Move |
| --- | --- | --- |
| An internal helper verified unreachable with no external callers, framework hooks, or dynamic dispatch | its own test covers it | delete the helper and the test |
| A handler for an error the guarded code cannot raise | a test mocks the error into existence | delete the handler and the mocking test |
| Two branches that do the same thing | one test each turns both green | collapse the conditional |
| A defensive check for a state the callers cannot produce | a test constructs the impossible state | delete the check, or move it to the boundary where the state can arrive |
| An internal parameter or option no production caller passes, not part of supported external API surface | a test passes it | delete the parameter |

The search outside the test tree identifies *candidates*, not confirmed dead code:
having no references in this repository does not establish that code is dead. A published
library function, exported module, or optional parameter may be used only by downstream
consumers. Framework hooks and callbacks can be invoked dynamically without direct static
references (for example, `BaseHTTPRequestHandler.handle_one_request` dispatching to a
subclass's `do_GET` method via `getattr`, or dynamic plugin and event dispatch).
Deleting external API surface or dynamic hooks alongside their tests leaves line coverage
unchanged at 100 percent, so coverage checks cannot detect the loss.

Therefore: across all deletion rules, treat absent local references as a candidate only.
Verify internal unreachability and strictly exclude supported external APIs and options,
framework lifecycle hooks, callbacks, and dynamic dispatch before deleting code or its tests.
When you cannot prove a state or entry point is unreachable, ask a human before you delete it.

Scope: the lines your change adds, the lines the gate shows uncovered, and the
functions you are changing. Test-only code you notice elsewhere is reported or filed,
not swept into an unrelated change.

### Steps 2 to 4: red-to-green without a new function

Test-driven development asks for a failing test before the production change. What has
to fail is an assertion under a test id you ran. Issue 412 says `normalize_path("logs/")`
must return `"logs"`:

```python
@pytest.mark.parametrize(
    ("raw_path", "expected"),
    [
        pytest.param("logs", "logs", id="plain"),
        pytest.param("logs//app", "logs/app", id="double-separator"),
        pytest.param("logs/", "logs", id="trailing-separator-issue-412"),
    ],
)
def test_normalize_path(raw_path, expected):
    assert normalize_path(raw_path) == expected
```

Run `test_normalize_path[trailing-separator-issue-412]`, watch it fail with the wrong
value, fix the code, watch it pass. That is the whole red-green cycle, with zero new
functions. The issue reference in the id is what makes the case a regression guard:
`grep issue-412` finds it, and anyone who later reshapes the test can name the case
that replaces it.

A new function is right when the act is new: a different entry point, a different
call, a different kind of outcome (a raise where the neighbors return). A different
input to the same call is a case.

## Cover through the public seam

A test that drives a real path from the module's front door covers many lines at once,
and covers them *because the behavior needed them*. A test that pokes one internal
covers one line and pins that internal in place.

The arithmetic matters at scale. Ten front-door tests can reach the same coverage as
sixty internal ones, at a sixth of the wall clock, a sixth of the maintenance surface,
and with the property that the next refactor breaks zero of them instead of sixty.

The failure mode to watch for is the coverage report used as a worklist read
line-by-line: "line 147 is red, write `test_line_147`". Read it as a *map* instead. A
cluster of red lines usually means one untested path, not eight untested lines.

A test that imports an underscore-prefixed name has left the seam. Either the caller's
test can reach the same lines with one more case, or nothing in production calls the
helper and step 1 applies.

## Assert on outcomes, build with builders

- **Outcome first.** Assert what the act produced: a return value, a raised error,
  state a reader of the system could observe. An assertion that a mock was called is
  acceptable only when the call *is* the observable contract: a message sent, a process
  spawned, a documented polling or cleanup contract (such as
  `resource.close.assert_called_once()`). A test whose only assertion is an incidental mock
  call passes for any implementation that makes the call, including a wrong one.
  Conversely, do not drop call-contract assertions merely because line coverage is
  held: a neighboring return-value assertion will still pass if `close()` is called
  twice or omitted, even while mutating the return line makes the survivor red. Retain
  observable call contracts unless a named surviving assertion guards the same contract.
- **Builders build state and never act.** Shared setup belongs in a builder or fixture
  that returns the state a test starts from. The call to the code under test stays in
  the test body. A fixture that performs the act hides the one line a reader needs, and
  makes every test that uses it the same test.
- **A real process only when the process is the subject.** Otherwise call the logic
  in-process through a production seam (see `references/pitfalls-and-time.md`, Shape 5).

## Parametrize as the default shape

**The consolidation trigger is mechanical:** two or more tests whose bodies differ by
one literal are one parametrized test. No judgment required.

```python
# BEFORE - fourteen functions differing by two literals each
def test_parses_iso_date(): assert parse("2026-01-02") == date(2026, 1, 2)
def test_parses_slash_date(): assert parse("2026/01/02") == date(2026, 1, 2)
# ... twelve more

# AFTER - one function, fourteen cases, fourteen independent pass/fail signals
@pytest.mark.parametrize(
    ("raw_value", "expected"),
    [
        ("2026-01-02", date(2026, 1, 2)),
        ("2026/01/02", date(2026, 1, 2)),
        # ...
    ],
    ids=["iso", "slash", ...],
)
def test_parses_supported_date_formats(raw_value, expected):
    assert parse(raw_value) == expected
```

Two properties to preserve when you do this:

- **Give explicit case identifiers.** They keep each case readable in a failure report
  and keep the node identifiers stable and mappable, which matters under a
  test-removal gate. Pytest makes colliding parameter identifiers unique by adding
  suffixes; it still runs every case, but the generated identifier set can change.
- **Keep the cases independent.** Parametrizing preserves one pass/fail signal per case.
  That is the whole point, and it is why parametrizing is not the same as merging.

## The unit is the act

What decides whether two tests are one test is the act: the call to the code under
test, with its input.

- **Same act, different input: cases.** One parametrized test, one id per input, one
  pass/fail signal per id.
- **Same act, same input, another fact about the outcome: one test.** N tests that
  each repeat the identical call to assert one more attribute of its result are one
  test with those assertions, or better, one comparison against the whole expected
  value so a failure shows every difference at once.
- **Different acts: different tests.** Never chain them. A test that acts, asserts,
  then acts again hides the second act behind the first failure and is two tests.

That boundary is what keeps consolidation from producing an omnibus test: several
inputs or several acts pushed through one body, where the first failure masks the rest
and the report names the test instead of the case.

| Situation | Move |
| --- | --- |
| N tests differ by one input literal | one parametrized test, N cases, explicit identifiers |
| N tests perform the same act and assert different facts about its outcome | one test, one act, those assertions (or one whole-value comparison) |
| N tests share expensive setup but perform different acts | one shared builder at the right scope, N tests |
| N tests assert the same thing through different entry points | keep the one at the behavior's seam, delete the rest, note why |
| N tests are byte-identical | one test; the rest are pure duplication |

## The consolidation pass

Run it when coverage reaches the bar, before declaring done, over the tests this change
added. It is the refactor step of red-green-refactor applied to the tests.

**1. List what you added.** New test functions, new cases, new builders. For each new
function, ask which row it is:

| What you see | Move |
| --- | --- |
| Same path as a sibling or an existing test, different input | fold into cases; use the existing parametrized neighbor if there is one |
| Same act as an existing test, another fact about the outcome | add the assertion to that test |
| Asserts only that a mock was called for an incidental interaction | rewrite to assert the outcome; drop it if another test already does; retain observable call-contract assertions unless a named surviving assertion guards the same contract |
| Imports a private helper | move the check to the caller's seam, usually as a case |
| Reaches production code verified internally unreachable (candidate from absent local callers; exclude supported external APIs/options, framework hooks, callbacks, and dynamic dispatch) | delete the code and the test |
| None of the above | it stays; a new act earns a new function |

**2. Prove nothing was lost.** These are the safe-deletion checks, scoped to your change:

- Coverage of the touched modules, at three decimals, is the same before and after.
- For each distinct production line the folded cases guard, break that line and watch
  the matching case go red, by its id. Prefer breaking the production line to
  corrupting a case's literal: the first proves the case still guards the code, the
  second only proves the case can fail. Restore at once: the break is a probe, not a
  production change, so it needs no test of its own.
- A regression case still goes red against the original broken behavior.

**3. Record the delta** with the completion claim, in the message and the PR body:
net-new test functions, net-new cases, test-line delta, all measured against the
change's base (not against an intermediate state of your own work). A framework's test
total counts cases, so it cannot show this; the delta can. Fewer test lines with coverage
held is a good outcome. "Nothing to consolidate" is a valid result when every new
function is a new act; say it, so the reader knows the pass ran.

**Limits.** Each one marks where a consolidation has gone too far:

- One act per test id.
- A parametrize shares one assertion template. If the body branches on the case
  (`if expected is None: ... else: ...`), it is two tests wearing one name.
- Golden and contract values are never collapsed: documented API examples, boundary
  and encoding cases, anything where the specific literal is the point.
- Builders never act.
- A regression case keeps its issue reference through every reshaping.

Worked, for a change that added five separators to a date parser and wrote one test
function per separator beside an existing two-case parametrized test: the five
functions become five cases of the existing test (ids `dot`, `space`, `underscore`,
`pipe`, `comma`). Breaking the production line handling the pipe separator in the parser
turns exactly `test_parses_supported_date_formats[pipe]` red (proving the surviving case
guards the production logic, not merely that the case can fail). Coverage is unchanged.
Net-new test functions: 0. Net-new cases: 5.

## Property-style where the invariant is cheap to state

Some behaviors are a single sentence that covers an infinite table: a round-trip
(`decode(encode(x)) == x`), idempotence (`f(f(x)) == f(x)`), an ordering that must be
total, a quantity that must be conserved, a parser that must never raise on any input.

Where the invariant is that crisp, a property test replaces a table of examples and
finds the case nobody thought of. Where it is not, do not force it: a property whose
statement is longer than the examples it replaces is a worse test.

Keep generated-input property tests out of the per-change gate if they are slow, and
pin any counterexample they find as an explicit regression case with a fixed input.

## What coverage cannot tell you

This is the load-bearing limitation, and it is a property of the measurement, not a
weakness of any particular tool.

**Measured on a real 318-test package** (baseline 95.353 percent), deselecting one test
at a time, which is coverage-equivalent to deleting it:

| Outcome | Count |
| --- | --- |
| coverage changed by exactly 0.000 percent | **10 of 12** |
| measurable drop | 2 of 12 (0.186 and 0.279 points) |

A rule that auto-passed a deletion whenever coverage held would have waved through
roughly **83 percent of genuine test deletions**.

Why:

- **Line coverage saturates.** Most tests exercise lines their siblings already cover,
  so removing one is invisible. The bigger and healthier the suite, the truer this gets,
  which is backwards from what you want in a safety net.
- **Coverage is blind to assertion strength by construction.** A test asserting a
  precise value and a test asserting nothing cover identical lines. Weakening a test in
  place is not even a removal, so an inventory gate misses it too, but coverage cannot
  see it *in principle*.
- **Corollary:** a 100 percent floor does not mean deleting a test will be noticed. It
  means every line is touched at least once, by at least one test, asserting anything
  at all.

**What to do instead.** Track test count and test node identifiers as a signal
*independent* of coverage, and never make one gate conditional on the other. They catch
disjoint failure modes: a coverage drop means code paths lost their only exercise; a
removed node identifier means a specific behavior stopped being asserted. If the
inventory gate is noisy, fix its *diagnosis* (say which removal it found and why) rather
than adding an escape hatch keyed on coverage.

Use three-decimal precision when comparing coverage numbers. At default precision, even
the drops that do exist round away.

## The tick test, and its degenerate forms

The anti-pattern: a test written for no reason except that a line was red.

Symptoms:

- Its name references a line, a branch, or a function rather than a behavior.
- Its body calls one function and asserts the call did not raise.
- It asserts on a literal truth, or on a mock's own configuration.
- It would not fail if the function's body were replaced with a different correct
  implementation, or with a wrong one.

The test for whether a test earns its place: **name the bug it would catch.** If you
cannot, it is not covering behavior, it is covering lines.

When a line resists an honest test, the answer is upstream of the test. Start at step
1 of the authoring order: a line no behavior needs is deleted, not covered. Restructure
the production code so the line is reachable honestly, then ask a human, and only then,
with explicit approval, an exclusion. "Write a tick test" is not a rung on that ladder.

## Patch coverage versus total coverage

A useful split when a suite is large enough that measuring the whole thing on every
change is expensive:

- **The per-change gate** asks: is every line this change added or modified executed by
  a test, and did the total not go down? That is answerable from the diff, and it is
  the thing a change can fairly be held responsible for.
- **The absolute floor** (100 percent per package, integration tier included) is
  measured on a schedule. A regression there files an issue rather than blocking an
  unrelated change.

This keeps the bar without making every change pay for the whole suite. The bar itself
does not move.

## Why suite lifecycle matters

One real suite, under exactly those three gates, all green throughout:

- **5,477 to 12,340 tests in six weeks**, 46 percent of it in the last two weeks.
- Per-test throughput actually *improved* over the same period. Job wall clock still
  went flat-to-up, because count outran throughput.
- Test density, about 11 tests per 100 lines of production code, was normal for the
  repository the whole time. Nothing looked wrong at any single moment.

That last point is the trap. There is no instant at which a growing suite looks
unhealthy. Only the trend does, and only if someone records it.

## Where the time actually goes

The following unpublished numbers are observations from one 10,820-test suite and one
1,003-test cost-profiled sample. They are an anecdote that shows why a local profile
matters, not a benchmark to generalize to another repository:

| Observation | Number |
| --- | --- |
| Slowest 5 percent of tests | **48 percent of wall clock** |
| Tests under 10 ms | 56 percent of the count, **6 percent of the time** |
| Fixed overhead per test | about **3.3 ms** |
| Phase split | setup 4.9 percent, **call 93.6 percent**, teardown 1.5 percent |
| Total fixture setup | 3.4 percent of the run |
| Collection of the full suite | 30.5 seconds, before any test runs |
| Processes: share of tests that spawn at all | 19.5 percent, averaging 8.6 spawns each |

Three conclusions for that measured suite:

1. **Cost concentrates in the slow tail, so prune by cost.** The slowest 5 percent held
   48 percent of the wall clock; every test under 10 ms together held 6 percent. Wall
   time is won in the tail. Executed item count matters through per-item runner overhead
   (3.3 ms per test item is about 40 seconds across 12,000 executed items before a single
   assertion runs), while function count affects collection time (30 seconds there)
   and maintenance surface (every test function is one more thing the next refactor has
   to carry). Distinguish fewer functions from fewer executed items: folding cheap
   near-duplicates into parametrized cases saves maintenance surface and module collection
   overhead, but preserves collected items, body executions, and function-scoped fixture
   setups. Runtime savings come only from measured reductions in repeated acts, setup,
   or spawns; it is not where the minutes are.
2. **Fixtures were not the main cost there.** 93.6 percent of the cost was inside test
   bodies. Narrowing a set of autouse fixtures that summed to 3.3 ms per test would have
   been churn for under 1 percent.
3. **Processes were concentrated there.** In the sample, two files held 97.7 percent
   of all spawns, so those files were the useful target.

## The suite budget

Write it down. An unwritten budget is never exceeded and never met.

Per tier:

- **Fast tier** (the per-change gate): a wall-clock number the whole tier must stay
  under. Membership follows measured duration and reliability, so cheap deterministic
  tests stay here even when they cross a process or network boundary.
- **Slower tiers**: tests whose measured duration or reliability would block the inner
  loop. Their budget may be a longer latency target or a schedule, depending on the
  project. Architecture alone does not assign a test to this tier.

Per test: a soft ceiling for the fast tier (a few hundred milliseconds is a reasonable
starting point) enforced by measurement, not by category label. A 20 ms integration-style
test belongs in the fast tier; a 2-second unit test that spawns a process does not.

## Measure before optimizing

Always, in this order:

1. **Durations.** The framework's slowest-N report. Two minutes of work, and it changes
   which lever you reach for.
2. **Phase split.** Setup versus call versus teardown, so you know whether you are
   fixing fixtures or bodies.
3. **A census of the specific resource you suspect**: process spawns with call-site
   attribution, connection counts, expensive-constructor call counts, import time.
4. **Only then** a profiler, on the narrowed target.

Two cautions from real profiling runs:

- **Load poisons wall clock.** A profile taken on a box at load average 60 inflates
  I/O-waiting work by roughly five to seven times. Lead with processor time and with
  deterministic counts (number of spawns, number of connections, number of constructor
  calls); use wall clock only for same-load A/B comparisons.
- **Instrumentation can lie about attribution.** In one run, a session-scoped fixture
  that globally patched process creation caused 99.3 percent of all spawns to be blamed
  on that one wrapper line, making per-site attribution unusable for the whole suite.
  Sanity-check that a census's top entry is a real call site before acting on it.

## Attack the tail

Measure the slow tail before choosing a lever. Common causes include:

- **Real process spawns.** Removing an unnecessary spawn is both a robustness fix (no
  invented timeout or kill under load) and often a wall-time win. See the ordered remedy
  in `references/pitfalls-and-time.md`, Shape 5.
- **Real network waits.** Blocking wait, not computation: in one measured A/B, removing
  real outbound requests cut 29.5 seconds from a 61-second file while user processor
  time barely moved.
- **Expensive per-test construction** that should be a session-scoped template copied
  per test.
- **Eager imports** paid by every parallel worker at startup.

## Consolidation triggers

Mechanical, so they do not need a judgment call. They apply twice: in every change, as
the consolidation pass over the tests that change added, and at the census, over the
suite.

| Trigger | Move |
| --- | --- |
| Two or more tests differing by one literal | one parametrized test with explicit case identifiers |
| Several tests performing the same act to assert different facts about its outcome | one test, one act, those assertions |
| N tests each rebuilding the same expensive object for different acts | one shared builder at the right scope, N thin tests |
| Several tests redundantly launch a process for the same contract | one real-process test for that contract; pure logic through a callable production seam |
| The same setup block copy-pasted across files | one shared builder, or a template built once and copied |
| A test whose only assertion is that a mock was called for an incidental interaction | assert the observable outcome, or delete it; retain observable call-contract assertions (cleanup, messaging, protocol) unless a named surviving assertion guards the same contract |
| A test that imports a private helper | cover the helper through its caller |
| Production code referenced only from the test tree, verified internally unreachable and not supported external API surface, framework hooks, callbacks, or dynamic dispatch | delete the code and its tests |
| A test whose name references a line or branch number | rewrite as a behavior test, or delete it |

The consolidation pass above has the worked before-and-after, the proof steps, and the
limits that stop a consolidation from becoming an omnibus test.

## Deleting a test: when it is right, and how to do it safely

### When deletion is legitimate

- An exact duplicate of another test.
- A case subsumed by a parametrized test that now includes it.
- A test asserting an implementation detail that no longer exists.
- A vacuous test (asserts a literal truth, or exercises code without an assertion
  when completing without error is not the intended contract). Do not confuse this
  with tests where not raising is itself the observable contract, such as accepting
  valid input or preventing a regression.
- A test whose subject was deleted, including production code verified internally
  unreachable and not part of supported external API surface, framework hooks,
  callbacks, or dynamic dispatch.

### When deletion is wrong

- It would leave a fixed bug unguarded. A regression guard may be reshaped (typically
  into a case of a neighboring parametrized test, with the issue reference in its id)
  when the replacement is named and re-verified red against the original broken
  behavior. It may not simply go.
- It would remove an assertion that guards an observable call contract (such as an
  exactly-once cleanup call like `resource.close.assert_called_once()`, a message emission,
  or a documented polling protocol) without a named surviving assertion guarding that
  exact contract. Unchanged line coverage and a surviving return-value assertion do not
  prove interaction contracts survived: in a defect where cleanup runs twice or not at
  all, a return-value assertion still passes while the cleanup contract fails.
- Code has no local callers in the repository but forms part of a supported external
  API, public option contract, framework lifecycle hook (such as dynamically dispatched
  HTTP or event handlers like `do_GET`), callback, or dynamic dispatch table. Absent
  local references make code a deletion candidate only; verification of internal
  unreachability is required.
- The literals are a golden or contract set where the specific values matter
  (documented API examples, boundary and encoding cases) rather than being "some
  value".
- Collapsing it into a sibling would lose fault isolation, so a failure would no longer
  say which case regressed.
- The only argument for removing it is that coverage did not drop. Measured, that is
  true for most genuine deletions and therefore proves nothing.

### The safe procedure under a coverage ratchet and a removal gate

1. **Provenance first.** Check the history of each candidate, and its id for an issue
   reference. Anything tracing to a bug fix is a regression guard and is governed by
   the rule above.
2. **Do the change.**
3. **Diff the node identifiers**, collect-only before and after. Every identifier that
   disappeared must be either on an explicit rename map (parametrizing is a rename, not
   a removal) or in the acknowledged-removal list with a reason. Watch for identifier
   deduplication changing the set silently.
4. **Diff coverage at three-decimal precision**, before and after. It must still be at
   the bar. Verified, not assumed, and remember it is a necessary check, not a
   sufficient one.
5. **Prove fault isolation survived.** Break each consolidated case one at a time
   (break the production line the case guards, or corrupt one parametrized literal or
   attribute if testing input handling) and confirm the specific case fails. Prefer
   breaking the guarded production line: it proves the case still guards the code,
   whereas corrupting an expected literal only proves the case can fail. This is the
   check that separates a real consolidation from a coverage-preserving loss of signal.
6. **For any regression-guard test being reshaped**, re-verify it still goes red
   against the original broken behavior.
7. **Record the acknowledgement** with the old-to-new identifier mapping and a one-line
   reason.

**For tests the current change added and nothing has merged yet** (the per-change
consolidation pass), steps 1, 3 and 7 are empty: there is no history, and no gate has
recorded the identifiers. Steps 4 to 6 are the proof, scoped to the touched modules:
coverage unchanged, each surviving case red when its guarded line breaks, each
regression case red against the original bug.

## The periodic census

Run it on a schedule, as maintenance, not as a response to a crisis. Record:

| Field | Why |
| --- | --- |
| Test count, per tier | the monotonic number; the whole point |
| Delta since last census | the trend, which is the only thing that looks wrong |
| Suite wall clock, per tier | what a person actually waits for |
| Share of time in the slowest 5 percent | tells you whether the tail is still the tail |
| Slowest 20 tests, by name | the actual worklist |
| Process spawn count, with call-site attribution | the most attackable cost, and a robustness signal |
| Count of tests carrying a timeout, sleep, retry, or flaky marker | the nondeterminism debt |
| Density: tests per 100 lines of production code | context for whether growth tracks the code |

Two numbers deserve special attention because nothing else reports them: the **growth
delta** and the **nondeterminism debt count**. Both only move if someone looks.

A census is also the natural moment to ask the question a per-change gate can never ask:
is this suite still testing the product, or is it testing itself? A production module
that has grown far beyond what its behavior needs will be mirrored by a test suite that
has grown with it. Consolidating the production code is sometimes the real test-suite
fix.

## Tiering

Tier by wall clock, not by unit-vs-integration architectural category. A 20ms
integration test belongs in the fast tier. A 5-second unit test that spawns a subprocess
belongs in the slow tier. Set a threshold (500ms is a reasonable starting point),
measure each test, assign accordingly.

**Critical clarification:** Tiering means "run less often in the dev inner loop" - NOT
"omit from the suite." The full suite still runs in CI, pre-commit, and before claiming
done. Coverage stays 100 percent. The "@pytest.mark.slow + skip in dev"
rationalization is the failure mode to guard against - tiering is a scheduling
optimization, not a coverage loophole.

### Python tiering

**Tag slow tests** with `@pytest.mark.slow` on any test above threshold.

**Fast-tier default** in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
addopts = "-m 'not slow'"
```

**Run all tiers** (CI, pre-commit, before claiming done):
`pytest --override-ini="addopts="` or `pytest -m ""`.

**Measurement step:** run `pytest --durations=0` once to get a full duration list.
Decorate tests above threshold, re-run with the fast filter to confirm. Re-measure
periodically - slow tests creep in silently.

### JVM tiering

**Tag slow tests** with JUnit 5's `@Tag("slow")` on test classes or methods.

```java
@Tag("slow")
class FullPipelineTest { ... }
```

**Fast-tier default** in the Gradle `test` task:

```kotlin
tasks.test {
    useJUnitPlatform { excludeTags("slow") }
}
```

**Separate task for the slow tier:**
`tasks.register<Test>("slowTest") { useJUnitPlatform { includeTags("slow") } }`.
Run `./gradlew slowTest` in CI and before claiming done to cover the full suite.

### .NET tiering

**Tag slow tests** with xUnit's `[Trait]`:

```csharp
[Trait("Category", "Slow")]
public async Task FullPipelineTest() { ... }
```

**Fast-tier run:**

```bash
dotnet test --filter "Category!=Slow"
```

**Full suite run** (CI and before claiming done): `dotnet test`.

## Machine detection

A skill only fires if an agent reads it. The durable version of every rule in this
skill is a check that runs whether or not anyone remembered. This section says which
pitfalls can be caught mechanically, by what kind of check, and how to land one.

### The three kinds of check

They are not interchangeable, and picking the wrong kind is why guards get abandoned.

| Kind | Catches | Cost | Fails when |
| --- | --- | --- | --- |
| **Static** (syntax tree or text pattern, in a linter) | Shapes visible in the source: a timeout literal, a sleep, two clock reads subtracted, an assertion on a literal truth | Near zero, runs on every edit | The shape is semantic (is this counter a fake clock or a legitimate call-counted stub?) |
| **Runtime guard** (a fail-closed fixture) | What a test *does*: opening a socket, spawning a process, writing outside a temporary root | Small per-test cost, needs a suppression path | The behavior is legitimate for some tests, so it needs an explicit opt-in marker |
| **Measurement** (a census with a recorded threshold) | Costs and trends: per-test overhead, spawn counts, import time, suite growth | A scheduled run | Treated as a gate on every change instead of a tracked number |

Rule of thumb: **prefer a runtime guard over a static check whenever the pitfall is
about what a test touches**, because a runtime guard cannot be evaded by writing the
same call a different way, and its failure message names the exact call site.

### Detectability per pitfall

Keyed to the shapes in `SKILL.md`, `references/pitfalls-and-time.md`, and this file.

| Shape | Kind | Status |
| --- | --- | --- |
| Stopwatch assertions (two clock reads subtracted inside an assertion) | Static | Implemented in repo AST linters (e.g., `bin/test-lint` for Python); review-time elsewhere. |
| Clock-derived value inside a numeric tolerance | Static | Same check, same status |
| Fake clock driven by read count | None | Deliberately not enforced. Distinguishing it from a legitimate call-counted stub is semantic, not syntactic. Review-time only. |
| Numeric timeout literal on a real process call in a test | Static | Implemented in repo AST linters (e.g., `bin/test-lint` for Python); review-time in other repos/languages. |
| Live resource where a seam would do | Runtime | A fail-closed socket and process guard is the right instrument |
| Test writes inside a real home directory | Runtime | In-process autouse audit-hook guard failing on writes outside temporary roots (subprocesses still require review) |
| Coupled to implementation detail | Weak static | An assertion on a call count is greppable but often legitimate. Advisory at best. |
| Vacuous assertion (asserting a literal truth) | Static | Trivial, language-agnostic, high precision |
| Test double silently answers unmodeled input | Runtime | The double raises; this is a design rule, not an external check |
| Module-level mutation of the module table in a test file | Static | Implementable; narrow and high precision |
| Expensive per-test setup | Measurement | Per-fixture and per-call cost census |
| Eager heavy import | Measurement | Import-time budget, plus a test asserting the submodule is absent after importing the package |
| Retry or flaky marker added without a linked issue | Static | Converts a silent retry into a tracked one |
| Suite growth and nondeterminism debt | Measurement | The periodic census in this file |

### Writing a static check that survives

Four properties, learned the hard way:

1. **An inline suppression marker, from day one.** A check with no escape hatch gets
   deleted the first time it is wrong. Require the marker to sit on the offending line,
   so it is visible in review and greppable for an audit.
2. **Name the file, line, and the exact shape matched.** "Wall-clock assertion at
   `test_queue.py:88`: two `monotonic()` reads subtracted inside an assert" is
   actionable. "Wall-clock violation" is not, and a check whose diagnosis is poor gets
   an escape hatch bolted on instead of being fixed.
3. **Scan test files only** for test-specific rules. Production code legitimately
   subtracts clock reads and legitimately passes timeouts.
4. **Precision over recall.** One false positive costs more trust than three misses
   cost bugs. Start from the narrow, unambiguous shape and widen only on evidence.

### Landing a guard

A check that would have prevented a pitfall belongs **on the main branch first**, via
its own small change, before it goes anywhere near the branch where you found the
problem.

Adding it to your current branch is cheaper for you and worse for everyone: no other
in-flight branch gets the protection until your work merges, and any branch that
introduces the same pitfall in the meantime does so undetected. Landing it on main
first means every branch inherits it on the next rebase, at the cost of one small extra
change.

Do it when the check is small, has no schema or interface implications, and the win is
"every current and future branch benefits". If it is larger or needs design discussion,
surface it as a proposal instead of slipping it into a small change.

**Expect the guard to find existing violations the moment it lands, and treat that as
the payoff rather than as an obstacle.** One isolation guard, landed this way,
immediately caught two pre-existing tests that had been quietly writing to a live
database. The guard justified itself before it ever prevented anything.

Sequence: build the check in a separate worktree off main, red-prove it against a known
violation, fix whatever it finds in the same change, land it, then rebase the feature
branch onto the protected main.

### Where these checks belong

- **Project-specific invariants** (this package must not be in the module table after
  importing that one; this lane may spawn at most N processes) belong in the project's
  own repository checks. They encode facts about one codebase.
- **General shapes** (a stopwatch assertion, a timeout literal in a test, a vacuous
  assertion, a retry with no linked issue) belong in a general-purpose code-quality
  linter, because every project has them. [aislop](https://github.com/scanaislop/aislop)
  is one such tool, and clock-shape detectors have been proposed there; the timeout
  literal, the vacuous assertion, and the untracked retry marker are the natural
  additions beside them.
- **Runtime guards** belong in the project's shared test configuration as autouse
  fixtures, with a documented marker for the tests that legitimately opt out. Keep
  resource opt-outs decoupled from tier classification: the marker authorizes the
  resource use, but tiering remains governed by measured duration and reliability. A
  cheap, deterministic test with an opt-out marker belongs in the per-change gate, not
  automatically demoted to a slower tier.

### What a check can never do

Three of this skill's rules have no mechanical form, and pretending otherwise is worse
than admitting it:

- **A fake clock driven by read count** is syntactically identical to a legitimate
  call-counted stub.
- **Whether a mock fakes the verify** depends on whether the mocked boundary is one the
  project owns, which no pattern can determine.
- **Whether a test asserts the behavior or the mechanism** is the judgment the whole
  skill exists to teach.

These stay in review and in this skill. The correct split is to automate every shape
that *is* syntactic, precisely so that review attention is spent on the three that are
not.
