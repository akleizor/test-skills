# test-skills

One agent skill for writing tests and keeping the suite and CI fast, forked from
[mtschoen/skills-working-method](https://github.com/mtschoen/skills-working-method)
with the other skills removed and local lessons added.

| Skill | Use it when |
| --- | --- |
| [`testing`](testing/) | About to write, change, consolidate or delete a test, fixture or test double, or when a test run or CI/CD pipeline is measurably slow |

`testing` is the single source of truth for both halves of the loop: deterministic,
minimal test authoring with a consolidation pass, and profile-first fixes for slow
suites, fixtures, parallelism, leaked processes, subprocess volume, tiering, and
hardware-floor CI/CD pipelines.

Local additions (in `testing/references/`): worker count on hybrid CPUs, unittest module
cleanups under pytest, per-element browser round trips, a `subTest` per source line,
durable-storage settings in test databases, and the full DAG work-span CI pipeline
methodology.

Upstream changes: `gh repo sync akleizor/test-skills`, then pull.

MIT, see `LICENSE`.
