# Fixtures and isolation

When fixture setup costs more than the test body, the answer is to pay the setup once
and let many tests share the result. Scope the fixture to the broadest unit that makes
correctness sense - don't cache test-mutated state across tests. A session-scoped
fixture that tests write into is a shared-mutable-state bug waiting to surface under
parallel runs.

Shared fixtures are in-process resources the test runner manages; persistent
environments are out-of-process resources that survive between test runner invocations.
Pre-warming pays cold-start costs before the suite or fan-out; verified fakes answer
spawn-volume bottlenecks at an owned seam.

## Shared fixtures

### Python shared fixtures

**Fixture scopes** - `scope` controls how often pytest tears down and re-runs the fixture:

| Scope | Runs once per... | Default? |
| --- | --- | --- |
| `"function"` | test function | yes |
| `"class"` | test class | |
| `"module"` | `.py` file | |
| `"session"` | entire test run | |

```python
@pytest.fixture(scope="session")
def db_connection():
    conn = create_connection()
    yield conn
    conn.close()
```

The default is `"function"` - one setup+teardown per test. When setup costs >100ms or
involves I/O (database connection, network, subprocess), session or module scope is
almost always the right call.

**`conftest.py` placement** - fixtures are visible to tests at the same level and below.
A fixture in `tests/conftest.py` is available to all tests. A fixture in
`tests/sub/conftest.py` is only available to tests under `tests/sub/`. Define expensive
shared fixtures high in the tree.

**`yield` for setup/teardown** - everything before `yield` is setup; everything after is
teardown. The fixture runs to completion even if the test fails.

```python
@pytest.fixture(scope="module")
def server(tmp_path_factory):
    base = tmp_path_factory.mktemp("server")
    proc = start_server(base)
    yield proc
    proc.terminate()
    proc.wait()
```

**Factory-as-fixture** - when tests need configured variants without duplicating setup
code, the fixture returns a builder function:

```python
@pytest.fixture(scope="session")
def make_user(db):
    def _make(role="viewer"):
        return db.create_user(role=role)
    return _make

def test_admin_access(make_user):
    user = make_user(role="admin")
    ...
```

**Cost model:** a 200ms database setup x 50 tests = 10 seconds per run with function
scope. Session scope: 200ms once. Module scope: 200ms x number of modules.

Keep each test isolated despite shared setup: use a per-test rolled-back transaction,
truncate-between-tests cleanup, or copy a session-scoped template per test.

### JVM shared fixtures

**JUnit 5 `@BeforeAll` without static** - use `@TestInstance(Lifecycle.PER_CLASS)` to share
setup across all tests in a class without requiring a static method:

```java
@TestInstance(Lifecycle.PER_CLASS)
class IntegrationTest {
    private Connection conn;

    @BeforeAll
    void startDatabase() {
        conn = Database.connect();
    }

    @AfterAll
    void stopDatabase() {
        conn.close();
    }
}
```

Before: 30 tests x 3s `@BeforeEach` = 90s. After: one `@BeforeAll` = 3s.

**JUnit 4 `@BeforeClass`** - requires a static method:

```java
public class IntegrationTest {
    private static Connection conn;

    @BeforeClass
    public static void startDatabase() {
        conn = Database.connect();
    }

    @AfterClass
    public static void stopDatabase() {
        conn.close();
    }
}
```

**`@RegisterExtension` with `ExtensionContext.Store`** - for resources that need a
defined lifecycle scoped to a class or suite:

```java
@RegisterExtension
static final DatabaseExtension DB = new DatabaseExtension();
```

Implement `BeforeAllCallback` and `AfterAllCallback`; store the resource in
`context.getStore(GLOBAL)` for session-scoped sharing across test classes.

### .NET shared fixtures

**xUnit `IClassFixture<T>`** - shared setup for all tests in a class. xUnit creates one
`T` instance before the first test and disposes it after the last:

```csharp
public class DatabaseFixture : IDisposable {
    public TestDatabase Db { get; } = new TestDatabase();
    public void Dispose() => Db.Dispose();
}

public class MyTests : IClassFixture<DatabaseFixture> {
    private readonly DatabaseFixture _fixture;
    public MyTests(DatabaseFixture fixture) { _fixture = fixture; }
}
```

**xUnit `ICollectionFixture<T>`** - share a fixture across multiple test classes in the
same collection:

```csharp
[CollectionDefinition("Database")]
public class DatabaseCollection : ICollectionFixture<DatabaseFixture> { }

[Collection("Database")]
public class OrderTests : { ... }

[Collection("Database")]
public class InvoiceTests : { ... }
```

Both `OrderTests` and `InvoiceTests` get the same `DatabaseFixture` instance.

**xUnit `IAsyncLifetime`** - for async setup/teardown:

```csharp
public class ServerFixture : IAsyncLifetime {
    public HttpClient Client { get; private set; }
    public Task InitializeAsync() { Client = await StartServerAsync(); return Task.CompletedTask; }
    public Task DisposeAsync() { Client.Dispose(); return Task.CompletedTask; }
}
```

**NUnit `[OneTimeSetUp]`** - per-fixture setup that runs once per test class (not once
per test):

```csharp
[TestFixture]
public class IntegrationTests {
    private IConnection _conn;

    [OneTimeSetUp]
    public void Setup() { _conn = Database.Connect(); }

    [OneTimeTearDown]
    public void Teardown() { _conn?.Dispose(); }
}
```

## Persistent environments

When the fixture outlives a single test class - a database container, a browser
instance, a running daemon - pay the boot cost once across the whole session (or
development day), not once per run.

### Python persistent environments

**`testcontainers-python`** - spin up Postgres, Redis, Kafka, or any Docker image and
keep it running for the session:

```python
from testcontainers.postgres import PostgresContainer

@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:16") as pg:
        yield pg.get_connection_url()
```

For inner-loop speed, pull the container start out of the test run entirely:
`docker compose up -d` before running tests, and connect with a hardcoded DSN in a
session-scoped fixture that just checks connectivity rather than booting a container.

**Selenium / Playwright browser reuse** - one browser per session, fresh context per
test:

```python
@pytest.fixture(scope="session")
def browser():
    with sync_playwright() as p:
        b = p.chromium.launch()
        yield b
        b.close()

@pytest.fixture
def page(browser):
    context = browser.new_context()  # cheap
    pg = context.new_page()
    yield pg
    context.close()
```

**Long-lived dev database** - keep the database running between test runs; truncate
between tests instead of restarting:

```python
@pytest.fixture(autouse=True)
def clean_tables(db):
    yield
    db.execute("TRUNCATE orders, users CASCADE")
```

**Docker Compose test stack** - manage out-of-band:

```bash
docker compose -f docker-compose.test.yml up -d
pytest tests/
docker compose -f docker-compose.test.yml down  # only on CI teardown
```

Tests connect via env-var DSN; no container lifecycle inside the test code.

### JVM persistent environments

**Persistent Android Virtual Device** - the lesson from a streaming-app test suite: a
persistent AVD beats Gradle Managed Devices for inner-loop speed. GMD cold-boots an
emulator per run (~2-3 minutes); a pre-running AVD takes 0 seconds because it's already
up.

```bash
# Start once at the beginning of a dev session
emulator -avd Pixel_4 -no-snapshot-save -no-boot-anim &
adb wait-for-device

# Run tests directly - no emulator startup cost
./gradlew connectedAndroidTest
```

Use `-no-snapshot-save` to keep the AVD clean between sessions without full cold boot.

**Gradle daemon** - the daemon caches JVM startup and build configuration across runs.
Confirm it's running:

```bash
./gradlew --status
```

First run of the day: `./gradlew test --daemon --parallel --configure-on-demand`.
Subsequent runs reuse the warm daemon automatically. If the daemon is repeatedly killed
(low memory, CI ephemeral runner), it's not helping - tune `org.gradle.jvmargs` heap
instead.

**Long-lived JDBC connection pool** - keep a connection pool alive in a JVM-level static
field or Spring `ApplicationContext` that's shared via `@RegisterExtension` at session
scope. Avoid opening a new connection per test class.

### .NET persistent environments

**`dotnet test --no-build --no-restore`** - when only test code changed, skip the build
and restore steps:

```bash
dotnet test --no-build --no-restore MyProject.Tests/
```

Cuts 5-15 seconds on mid-size projects where MSBuild dominates cold runs.

**`dotnet watch test`** - rebuild and re-run on file change during development:

```bash
dotnet watch test --project MyProject.Tests/
```

**Persistent Postgres in Docker** - pull lifecycle management out of the test code:

```bash
docker run -d --name testdb -p 5432:5432 -e POSTGRES_PASSWORD=test postgres:16
```

Tests connect via `"Host=localhost;Database=test;Username=postgres;Password=test"`. Use
EF Core's `UseNpgsql` rather than `UseInMemoryDatabase` - in-memory providers don't catch
SQL dialect issues, constraint violations, or transaction semantics.

**Persistent Kestrel / IIS Express** - for integration tests against a running API, keep
the host alive across test classes rather than `WebApplicationFactory.CreateClient()`
per class:

```csharp
[CollectionDefinition("Api")]
public class ApiCollection : ICollectionFixture<ApiFixture> { }

public class ApiFixture : IAsyncLifetime {
    public HttpClient Client { get; private set; }
    public Task InitializeAsync() { /* start host once */ }
    public Task DisposeAsync() { /* stop host once */ }
}
```

### Cross-language coordination

When parallel agents share a persistent emulator or daemon, port and PID conflicts
emerge. The pattern: allocate ports from a per-agent range (agent 1 uses 5555-5559,
agent 2 uses 5560-5564) rather than competing over a single fixed port. On test exit,
clean up reliably - `atexit` hook in Python, `try/finally` in JVM and .NET, signal traps
where daemons need SIGTERM. For slow idempotent one-time configuration on a long-lived
emulator, simulator, or container (UI/locale settings, seeded schema, daemon warm-up),
write a stamp file keyed by instance ID and remove it on every erase or recreate path so
warm runs skip repeated IPC stalls without drifting out of sync. See
`superpowers:dispatching-parallel-agents` for the broader orchestration pattern.

## Pre-warming

Cold-start costs - first-run package installs, model downloads, JIT warm-up, emulator
first-boot - are environment-level, not test-level. Pay them once, before the suite (or
before dispatching parallel agents), not once per test.

### Python pre-warming

Install dependencies before fan-out so each worker inherits a populated environment, and
reuse virtualenvs across runs rather than rebuilding them.

- With `uv`: build a relocatable lockfile-keyed virtualenv
  (`uv venv --relocatable` + `uv sync --locked --no-install-project`), publish its files
  read-only (`chmod a-w`) via atomic `rename` (never `mv` onto an existing directory),
  and give each job an isolated clone via same-filesystem hardlink (`cp -al` on Linux)
  or copy-on-write preserving symlinks (`cp -cRP` on macOS). Key on the lockfile, not the
  full project manifest, so non-dependency edits do not churn the cache.
- With `pip`: set `PIP_CACHE_DIR` explicitly in CI (`~/.cache/pip` default). When
  network access is intermittent, pre-build a local wheel directory
  (`pip wheel --wheel-dir ./wheels -r requirements.txt`) and install offline
  (`--no-index --find-links ./wheels`).

### CI runner caches

- **Self-hosted runners:** Prefer persistent host-local caches (cloned per job via
  hardlink/CoW with read-only source files, never a shared writable symlink) and local
  bare git mirrors (`.git/objects/info/alternates`) over remote archive caches. Own
  cache eviction in one scheduled host pruner with liveness checks, never in-job age
  timers shorter than max job timeout.
- **Ephemeral hosted runners:** Lockfile-only cache keys miss compiled test and lint
  objects once a primary key hits. Key incremental compiler caches (`GOCACHE`,
  `CARGO_TARGET_DIR`) by source + lockfile hashes with prefix `restore-keys` shared
  across test and lint jobs, and compile multiple test binaries sequentially inside each
  VM so the build cache is reused cleanly.

### JVM pre-warming

Pre-populate the Gradle cache before dispatching parallel agents. A single warm-up
invocation downloads all dependencies and wrapper binaries:

```bash
./gradlew dependencies --dry-run
```

Key cache directories:

- `~/.gradle/caches` - downloaded artifacts and compiled build scripts.
- `~/.gradle/wrapper/dists` - Gradle wrapper binaries.

For Android: pre-install the system image before any emulator run. A cold `sdkmanager`
fetch inside a parallelized agent is a multi-minute blocking download.

```bash
sdkmanager --install "system-images;android-34;default;x86_64"
```

Run this once, before fan-out, on the machine or in the CI layer. The emulator itself
(`emulator -avd <name> -no-window`) can then start without triggering any further SDK
fetches.

### .NET pre-warming

Run `dotnet restore` once at the workspace root before fan-out. This populates
`~/.nuget/packages` - the global package cache shared across all projects on the
machine. Subsequent `dotnet build` and `dotnet test` invocations in parallel agents
resolve entirely from the local cache.

```bash
dotnet restore
```

The NuGet HTTP source is only contacted when a package version is absent from the
global cache. For CI layers or isolated machines, use
`dotnet restore --packages ./local-nuget` to redirect to a directory that can be
restored from a cache artifact.

## Verified fakes at an owned seam

The one sanctioned way to fake a boundary you own, and the measurements to take before
betting a campaign on it.

### When verified fakes apply

The spawn-volume branch of the decision tree sent you here: a suite spends its wall
clock launching short-lived subprocesses (git, CLI tools) because many integration tests
drive real orchestration against the real external tool, and production-side dedup alone
cannot get the volume down far enough.

### The pattern

Precedented shape, not an invention: owner-maintained fakes with fidelity via contract
tests (Google SWE book ch.13 "Test Doubles"), verified fakes
([pythonspeed.com/articles/verified-fakes](https://pythonspeed.com/articles/verified-fakes/)),
and the practical-test-pyramid contract-test half (Fowler). JGit maintains
InMemoryRepository purely for tests, with its command subset tested against the real
thing.

1. **Seam**: the sanctioned wrapper module every subprocess call routes through. A
   fixture patches the consumer's import sites with methods of a fake instance.
   Production code stays untouched.
2. **Fake**: a small in-memory model of ONLY the behaviors the code under test observes
   (branches, opaque commit ids, dirty-file set, failure-mode switches). Fidelity to
   the observed surface, never to the tool in general.
3. **Contract suite**: one parametrized test module runs against BOTH the real
   implementation (on a real temporary instance of the external tool) and the fake,
   pinning agreement on every modeled behavior. It runs in the normal suite - the real
   leg is dozens of calls, not thousands. This is the load-bearing piece; without it
   the fake is a canned mock.
4. **Split audit**: classify the expensive tests into orchestration-asserting (migrate
   to the fake) and external-tool-semantics (keep real - they are the integration tier
   and the contract suite's justification).

### Measure the payoff floor first

Before estimating savings, profile the per-test spawn floor from call sites the fake
structurally cannot intercept: raw calls elsewhere in production code that bypass the
seam, and function-local imports that defeat patching. Net saving per migrated test =
seam-routed spawns minus that floor. In the campaign that produced this reference, an
unmeasured floor of ~18 of ~25 spawns per test made the initial estimate 7x too
optimistic; the real lever turned out to be routing the stray call sites through the
seam before migrating tests.

Migration order that follows: route stray call sites through the seam first (production
refactor, contract-pin each routed function), then migrate tests in batches with a spawn
re-census per batch.

### Regression-guard with counts, not clocks

Assert spawn counts per test or per suite (from the census instrumentation). Counts are
deterministic and load-independent; wall clock on shared runners is noise-dominated
(co-tenant load and runner heterogeneity swamp sub-20% wins).

### What a verified fake is not

- **An in-process reimplementation of the tool** (e.g. a pure-Python git library
  replacing git): a different real implementation changes the system under test - tests
  then verify the library's semantics, not the shipped tool's.
- **Canned-transcript subprocess mocks** (pre-recorded argv->output maps): tautological
  for stateful sequences - the transcript encodes the very behavior the test should be
  free to exercise.
