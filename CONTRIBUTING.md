# Contributing to DhyutimaanRobotics

DhyutimaanRobotics is part of the DhyutiLABS / Dhyutimaan family of autoresearch skill bundles. Contributions are welcome.

## What contributions look like

The bundle is small (four skills, one schema, a few examples), so most contributions fall into a handful of shapes:

- **Skill edits** — improvements to `SKILL.md` content: clearer triggers, better worked examples, sharper failure-mode lists, additional benchmarks or hardware platforms in the survey skill.
- **Schema evolution** — additions or refinements to `skills/robotics-scaffold/references/verification.schema.json`. Schema changes are breaking by default; bump the bundle's minor version and document in `CHANGELOG.md`.
- **New worked examples** — concrete spec / scaffold / analysis traces under `examples/`. Good examples are the bundle's best documentation.
- **Cross-bundle synergies** — if you find a clean connection to DhyutimaanCV, Forensics, or PI, surface it in the survey skill's cross-bundle section.
- **Indian-context updates** — current Indian robotics labs, funding calls, deployment programs, and hardware-availability notes age quickly. PRs that refresh the relevant section of the survey skill are high-value.

## Methodological commitments — please don't dilute these

Three commitments are inherited from the Dhyutimaan family and are non-negotiable:

1. **Falsifiable hypotheses** — every problem spec includes an intervention, metric, and threshold. PRs that loosen this fail review.
2. **Mandatory reference / OOD evaluation** — in-distribution-only evaluation is rejected at the spec stage.
3. **Adversarial post-hoc analysis** — the analysis skill is suspicious by default. PRs that soften it ("celebrate the headline number") fail review.

Robotics-specific commitments:

- Sim and real are reported separately, never averaged.
- Cost is first-class (USD, plus INR when Indian context is in scope).
- Frameworks are wrapped, not reimplemented.
- Safety envelopes are mandatory for any hardware work.

## How to propose a change

1. Open an issue describing the change and why. For sizeable changes (new skill, schema-breaking edit, deletion of a section), discuss in the issue before opening a PR.
2. Fork, branch from `main`, name the branch `<type>/<short-description>` (e.g. `feat/add-mobile-aloha-hardware-section`, `fix/spec-step-numbering`, `docs/contributing`).
3. Edit. Keep `SKILL.md` files under 500 lines; descriptions under 1024 characters.
4. Validate locally:
   ```bash
   python3 -c "import yaml, re, pathlib; [yaml.safe_load(re.match(r'^---\n(.*?)\n---\n', p.read_text(), re.DOTALL).group(1)) for p in pathlib.Path('skills').glob('*/SKILL.md')]"
   python3 -c "import json; json.load(open('skills/robotics-scaffold/references/verification.schema.json'))"
   ```
5. Update `CHANGELOG.md` under an `[Unreleased]` heading.
6. Open the PR with a brief rationale and a link to the issue.

## YAML frontmatter rules

These are the constraints that bit during initial development and are worth re-flagging:

- **Description length is a hard ceiling of 1024 characters.** Anything longer breaks `skill-creator` validation.
- **No literal `: ` (colon-space) inside the description field unless quoted.** YAML treats it as a mapping separator.
- **Names must be hyphenated lowercase and match the directory name.**

## Skill body rules

- Reference the skill's own outputs by the filenames in the pipeline contract (`robotics-knowledge-base.md`, `problem-spec.md`, `verification.json`, `analysis-report.md`). Downstream skills parse these.
- Don't rename section headers in the problem-spec or analysis-report output templates — downstream skills parse them positionally.
- Section numbering in the problem-spec must remain continuous (1–19 at v0.1.0). If you insert, renumber the rest and update every cross-reference in the scaffold and analysis skills.

## Code of conduct

Be civil. Disagree on technique; never on people.

## License

By contributing, you agree your contributions are licensed under the MIT License (see `LICENSE`).
