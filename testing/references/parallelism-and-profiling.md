# Parallelism and profiling

Profiling is the first action, not the last. Two minutes running the suite under a
profiler tells you which phase is slow - fixture setup, teardown, or test body - and
that changes everything about which lever you reach for next. Two hours guessing at
parallelism or fixture restructuring without a profile almost always targets the wrong
hotspot.

Parallelism helps when CPU is underutilized during runs and tests are genuinely
independent. It doesn't help when the bottleneck is a single serialized setup step -
parallel workers all wait on the same thing. Before flipping the switch, audit for
shared mutable state - global singletons, ambient env vars, in-process caches - that
produces intermittent failures under parallel runs. Profile first; if CPU is the
bottleneck, proceed to the parallelism section.

## Profiling

### Python profiling

**`pytest --durations=N`** - built-in slowest-N report. No install required.

```bash
pytest --durations=20
```

Output shows phase per test (`setup`, `call`, `teardown`). If setup dominates, see
`references/fixtures-and-isolation.md`. If a single `call` entry dominates, investigate
that test body.

```text
slowest 20 durations
8.43s setup    tests/test_api.py::test_full_stack
3.12s call     tests/test_import.py::test_heavy_module
0.91s teardown tests/test_db.py::test_migration
```

**`pyinstrument`** - sampling profiler, low overhead. Recommended for a first look.

```bash
pip install pyinstrument
pyinstrument -m pytest tests/
```

Produces a flamegraph-style tree in the terminal. Identifies which functions inside
fixture code consume the time.

**`pytest-profiling`** - cProfile-backed per-test profile.

```bash
pip install pytest-profiling
pytest --profile tests/
```

Writes `.prof` files per test. Heavyweight - use selectively when `pyinstrument` points
at a hot function but doesn't show enough call depth.

**`python -X importtime`** - surfaces slow imports during collection. Useful when
`--collect-only` takes several seconds even before tests run.

```bash
python -X importtime -m pytest --collect-only 2>&1 | sort -t: -k2 -n | tail -20
```

**`pytest --collect-only`** - sanity check to separate collection time from
test-execution time. If collection alone takes >5 seconds, the import-time tool above is
the next step. `py-spy` is another low-overhead sampling profiler for attaching to a
running suite.

### JVM profiling

**Gradle `--profile`** - generates an HTML report at `build/reports/profile/`.

```bash
./gradlew test --profile
```

Open the HTML report and look at the "Tests" section for per-test durations and the
"Configuration" section for configuration-phase overhead. If configuration takes longer
than test execution, `--configuration-cache` is the fix.

**Java Flight Recorder** - for deep JVM-level profiling when `--profile` shows test
execution is slow but doesn't narrow the cause.

```bash
./gradlew test -Dorg.gradle.jvmargs="-XX:+FlightRecorder \
  -XX:StartFlightRecording=filename=test.jfr,dumponexit=true"
```

Open `test.jfr` in JDK Mission Control. Heavyweight - use when the HTML profile shows a
specific test module is slow and you need to attribute it to a method.

**async-profiler** - sampling profiler that produces flame graphs without JVM overhead.
Attach to the test JVM via PID or via the Gradle agent argument. See `async-profiler`
GitHub for current attach syntax.

**Gradle `--scan` and `--configuration-cache`** - `./gradlew test --scan` provides a
hosted build scan with configuration/execution breakdown. `--configuration-cache`
(stable since Gradle 8) skips re-evaluating build scripts on repeat runs with unchanged
inputs. Pays back on multi-module projects with stable configurations.

### .NET profiling

**`dotnet test --logger "console;verbosity=detailed"`** - per-test timing with no extra
tooling.

```bash
dotnet test --logger "console;verbosity=detailed"
```

Shows `Passed`, `Failed`, or `Skipped` per test with elapsed time in milliseconds. The
baseline before reaching for heavier tools.

**`dotnet-trace`** - for tracing the test host process. Requires the test host PID;
launch the tests in a separate terminal and attach.

```bash
dotnet-trace collect --process-id <pid> --output test-trace.nettrace
```

Open in PerfView or Visual Studio's diagnostic tools. Use when `--logger` shows a
specific test is slow but doesn't explain why.

**VSTest `--diag`** - diagnostic log for test infrastructure issues (slow test
discovery, slow data adapters, adapter crashes).

```bash
dotnet test --diag test-diag.log
```

Look for lines with `Adapter` or `Discovery` in the log. If discovery dominates the run
time, a test adapter configuration issue is the likely cause, not the tests themselves.

**BenchmarkDotNet caveat:** BenchmarkDotNet is for microbenchmarking hot paths in
production code, not for diagnosing test suite speed. Do not reach for it when the
question is "why are my tests slow." It adds significant overhead and measures the wrong
thing.

## Parallelism

### Python parallelism

**Install `pytest-xdist` and run with `-n auto`:**

```bash
pip install pytest-xdist
pytest -n auto tests/
```

`-n auto` spawns one worker per CPU core. `-n 4` caps at 4 workers.

**Worker count on hybrid CPUs (Apple silicon):** `-n auto` counts efficiency cores too,
and on a machine where most cores are efficiency cores the extra workers queue on slow
cores and every worker pays the import of heavy dependencies. Measured on a 6
performance + 12 efficiency Mac mini: 18 workers ran three suites 1.6-2x slower than 10.
Set the default once, in `conftest.py`, through xdist's own hook, so nobody has to
remember a flag:

```python
import subprocess

def pytest_xdist_auto_num_workers(config):
    try:
        fast, slow = (int(subprocess.check_output(
            ["sysctl", "-n", f"hw.perflevel{i}.physicalcpu"], text=True)) for i in (0, 1))
    except (OSError, ValueError, subprocess.CalledProcessError):
        return None          # not Apple silicon: xdist's default
    return fast + slow // 3
```

Measure 3-4 counts back to back on the real suite; heavy-import suites (ML frameworks)
can peak at the performance-core count alone. Put `-n auto --dist worksteal` in
`addopts` so bare `pytest` is parallel and `-n0` gives a serial run for a debugger.

**unittest `addModuleCleanup` under pytest:** pytest runs `setUpModule` but never the
cleanups it registers, so a module-wide patch leaks into every later module on the same
worker - a failure that looks random because it depends on which files share a worker.
Run them from a module-scoped autouse fixture in `conftest.py`: `yield;
unittest.case.doModuleCleanups()`.

**Distribution modes** - choose based on fixture design:

- `--dist loadscope` groups tests by module or class. Tests in the same class share a
  worker, so class-scoped fixtures run once per class instead of once per worker. Best
  when fixtures are expensive and class-scoped.
- `--dist worksteal` keeps workers busy by stealing from busy queues. Best for suites
  with uneven test durations - fast workers pick up remaining work rather than idling.

```bash
pytest -n auto --dist loadscope tests/
pytest -n auto --dist worksteal tests/
```

**Session-scoped fixture pitfall:** With xdist, a `scope="session"` fixture runs once per
worker process, not once per session. A fixture that boots a database or downloads a
model will run N times for N workers.

Mitigation: use a file lock to ensure only one worker performs the expensive
initialization, or accept the cost and use `scope="module"` instead. The `pytest-xdist`
docs include a `tmp_path`-based lock pattern for this.

**Detecting hidden shared state:** if tests pass with `pytest` but fail with
`pytest -n auto`, the failure is almost always shared mutable state - a global variable,
a monkeypatch that wasn't restored, an environment variable mutation. Bisect with
`-n 2` to narrow to a pair of tests, then audit the conflicting state.

### JVM parallelism

**Gradle multi-module parallel builds:**

```bash
./gradlew test --parallel
```

Or set permanently in `gradle.properties`:

```properties
org.gradle.parallel=true
```

Runs independent subproject builds in parallel. Each subproject still runs its own tests
serially by default - combine with JUnit 5 parallel execution for intra-project
concurrency.

**JUnit 5 parallel test execution** - add to `src/test/resources/junit-platform.properties`:

```properties
junit.jupiter.execution.parallel.enabled=true
junit.jupiter.execution.parallel.mode.default=concurrent
junit.jupiter.execution.parallel.mode.classes.default=concurrent
```

`mode.default=concurrent` runs methods within a class in parallel.
`mode.classes.default=concurrent` runs classes in parallel. Both together maximizes
concurrency.

**Static state pitfall:** JUnit 4 created a new test instance per test method, so static
fields were effectively reset. JUnit 5 with `@TestInstance(Lifecycle.PER_CLASS)` reuses
the same instance - static and instance fields persist across tests in the same class.
Parallel execution amplifies this: two methods racing on the same instance field
produces intermittent failures that are hard to reproduce serially.

Fix: eliminate mutable static state, use `@TestInstance(Lifecycle.PER_METHOD)` (the
default), or synchronize explicitly with `@Execution(ExecutionMode.SAME_THREAD)` on
specific tests.

### .NET parallelism

**xUnit parallel model** - xUnit parallelizes at the collection level by default. Tests
in the same collection run serially; tests in different collections run in parallel.

`xunit.runner.json` knobs:

```json
{
  "parallelizeAssembly": true,
  "parallelizeTestCollections": true,
  "maxParallelThreads": 0
}
```

`maxParallelThreads: 0` means one thread per logical CPU. Place `xunit.runner.json`
alongside the test project file.

**Disabling parallelism for a collection** - when a set of tests shares infrastructure
that can't run concurrently:

```csharp
[CollectionDefinition("serial", DisableParallelization = true)]
public class SerialCollection { }

[Collection("serial")]
public class MySerialTests { ... }
```

**MSTest:**

```csharp
[assembly: Parallelize(Workers = 0, Scope = ExecutionScope.MethodLevel)]
```

Place in `AssemblyInfo.cs` or any file in the test project.

**NUnit:**

```csharp
[assembly: Parallelizable(ParallelScope.All)]
```

Or at the fixture level:

```csharp
[TestFixture]
[Parallelizable(ParallelScope.Children)]
public class MyTests { ... }
```
