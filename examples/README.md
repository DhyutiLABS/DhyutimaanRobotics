# Examples

Worked examples and reference pipeline outputs. Start here if you want to see what the bundle produces before running it.

## Files

- **`example-spec-cloth-folding.md`** — a full `problem-spec.md` for the bimanual cloth-folding study on LeRobot SO-100s, Indian context. Shows what the `robotics-problem-spec` skill emits.
- **`example-spec-swarm-coverage.md`** — a full `problem-spec.md` for decentralized aerial swarm coverage on Crazyflies, Indian context. Shows the swarm / hive-mind path.
- **`example-knowledge-base-stub.md`** — an abbreviated `robotics-knowledge-base.md` showing the structure of the literature-survey output.
- **`example-analysis-report-stub.md`** — an abbreviated `analysis-report.md` showing the structure of the adversarial-analysis output.

These are illustrative scaffolds, not real experimental results. Real results will follow as the bundle is exercised.

## Reading order

For a first read:

1. `example-knowledge-base-stub.md` — what a literature survey result looks like
2. `example-spec-cloth-folding.md` — what a fully specified problem looks like
3. `example-analysis-report-stub.md` — what the adversarial analyst returns

For the swarm pipeline:

1. `example-knowledge-base-stub.md` (the swarm section)
2. `example-spec-swarm-coverage.md`

## How these were produced

Each example is the artifact a downstream consumer would see after running the corresponding skill. The cloth-folding and swarm specs are the same two worked examples that appear inline in `skills/robotics-problem-spec/SKILL.md`, lifted out as standalone files for discoverability from the GitHub tree view.
