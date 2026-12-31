# testing

A single skill for the whole testing loop. It fires when a test, fixture, or test double
is written, changed, merged, or deleted, and when a test suite, inner loop, or CI/CD
pipeline is slow enough to block work.

## What it does

- **Writing and consolidating tests:** observable behavior over implementation detail,
  four pre-write questions, pitfall remedies, the authoring order (widen, parametrize,
  only then add a function), and a consolidation pass with proof steps.
- **Profiling and speeding up suites and CI:** profile-first commands, a nine-branch
  decision tree (shared fixtures, persistent environments, pre-warming, parallelism,
  sleeps and pitfalls, leaked processes, wall-clock tiering, verified fakes for spawn
  volume, redundant test folding, and hardware-floor CI/CD pipelines), and the full DAG
  work-span bound with portable TIA, shard, stamp, merge-queue, and hermeticity rules.

Speed work speeds up setup and never mocks a boundary the project owns, weakens
assertions, lowers coverage, or replaces authoritative integration tests with mocks.
Tiering means running a test less often in the inner loop - never omitting it; the full
suite still runs in CI, pre-commit, and before claiming done.

## Install

Via the skills-dev installer (clone [skills-dev](https://github.com/mtschoen/skills-dev)
first):

```bash
# Unix / macOS
./install-skills.sh -y testing

# Windows
install-skills.bat -y testing
```

Installs to `~/.agents/skills/testing/` (or wherever your agent harness reads skills
from). The installer copies `SKILL.md` + `references/` and excludes development-only
files (this `README.md`, `LICENSE`, `evals/`, `workspace/`).

## Layout

```text
testing/
  SKILL.md                              principles, pre-write questions, pitfalls, decision tree
  README.md                             this file
  references/
    pitfalls-and-time.md                time shapes, clock injection, process cleanup, real resources, anti-patterns
    fixtures-and-isolation.md           shared fixtures, persistent environments, pre-warming, verified fakes
    parallelism-and-profiling.md        per-language profilers, parallel runners, hybrid CPU sizing
    coverage-and-lifecycle.md           authoring order, consolidation, coverage limits, tiering, census, machine detection
    swift.md                            Swift Testing under SwiftPM and Linux/macOS package splits
    ci-pipeline.md                      hardware-floor CI/CD pipeline methodology and deployment recipes
  evals/                                pushback-style eval harness (dev-only)
  workspace/                            eval scratch + canned mock_repo (dev-only)
```

Each reference holds Python / JVM / .NET sub-sections where applicable. Agents navigate
by topic (for example, "I need to parallelize") and find the language section that
matches the project.

## License

MIT - see `LICENSE`.
