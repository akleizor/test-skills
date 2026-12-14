# Pre-warming

Cold-start costs - first-run package installs, model downloads, JIT warm-up, emulator first-boot - are environment-level, not test-level.
Pay them once, before the suite (or before dispatching parallel agents), not once per test.

## Python

Install dependencies before fan-out so each worker inherits a populated environment, and reuse virtualenvs across runs rather than rebuilding them.

- With `uv`: build a relocatable lockfile-keyed virtualenv (`uv venv --relocatable` + `uv sync --locked --no-install-project`), publish its files read-only (`chmod a-w`) via atomic `rename` (never `mv` onto an existing directory), and give each job an isolated clone via same-filesystem hardlink (`cp -al` on Linux) or copy-on-write preserving symlinks (`cp -cRP` on macOS). Key on the lockfile, not the full project manifest, so non-dependency edits do not churn the cache.
- With `pip`: set `PIP_CACHE_DIR` explicitly in CI (`~/.cache/pip` default). When network access is intermittent, pre-build a local wheel directory (`pip wheel --wheel-dir ./wheels -r requirements.txt`) and install offline (`--no-index --find-links ./wheels`).

## CI runner caches

- **Self-hosted runners:** Prefer persistent host-local caches (cloned per job via hardlink/CoW with read-only source files, never a shared writable symlink) and local bare git mirrors (`.git/objects/info/alternates`) over remote archive caches. Own cache eviction in one scheduled host pruner with liveness checks, never in-job age timers shorter than max job timeout.
- **Ephemeral hosted runners:** Lockfile-only cache keys miss compiled test and lint objects once a primary key hits. Key incremental compiler caches (`GOCACHE`, `CARGO_TARGET_DIR`) by source + lockfile hashes with prefix `restore-keys` shared across test and lint jobs, and compile multiple test binaries sequentially inside each VM so the build cache is reused cleanly.

## JVM

Pre-populate the Gradle cache before dispatching parallel agents.
A single warm-up invocation downloads all dependencies and wrapper binaries:

```bash
./gradlew dependencies --dry-run
```

Key cache directories:

- `~/.gradle/caches` - downloaded artifacts and compiled build scripts.
- `~/.gradle/wrapper/dists` - Gradle wrapper binaries.

For Android: pre-install the system image before any emulator run.
A cold `sdkmanager` fetch inside a parallelized agent is a multi-minute blocking download.

```bash
sdkmanager --install "system-images;android-34;default;x86_64"
```

Run this once, before fan-out, on the machine or in the CI layer.
The emulator itself (`emulator -avd <name> -no-window`) can then start without triggering any further SDK fetches.

## .NET

Run `dotnet restore` once at the workspace root before fan-out.
This populates `~/.nuget/packages` - the global package cache shared across all projects on the machine.
Subsequent `dotnet build` and `dotnet test` invocations in parallel agents resolve entirely from the local cache.

```bash
dotnet restore
```

The NuGet HTTP source is only contacted when a package version is absent from the global cache.
For CI layers or isolated machines, use `dotnet restore --packages ./local-nuget` to redirect to
a directory that can be restored from a cache artifact.
