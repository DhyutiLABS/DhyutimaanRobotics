# DhyutimaanRobotics

**Autoresearch skill bundle for robotics and AI-in-robotics** — part of the DhyutiLABS / Dhyutimaan family.

DhyutimaanRobotics scaffolds end-to-end robotics research pipelines as agentic Claude skills. It follows the same four-skill contract as DhyutimaanPI, DhyutimaanCV, and DhyutimaanForensics, specialized for robot learning, simulation, sensor modelling, multi-agent / swarm coordination, and hardware validation.

## The four-skill pipeline

| # | Skill | Reads | Produces |
|---|---|---|---|
| 1 | `literature-survey-robotics` | user query, uploaded papers | `robotics-knowledge-base.md` |
| 2 | `robotics-problem-spec` | knowledge base + user intent | `problem-spec.md` |
| 3 | `robotics-scaffold` | `problem-spec.md` | runnable codebase + `verification.json` |
| 4 | `robotics-analysis-report` | `verification.json` + spec | `analysis-report.md` |

`verification.json` is the non-negotiable inter-agent contract between scaffold and analysis, validated against a literal JSON Schema at `skills/robotics-scaffold/references/verification.schema.json`. The Analyst is **adversarial by design** — its job is to refute, not to celebrate.

## Install

The bundle is delivered as a directory of Claude skills. There is nothing to `pip install` for the bundle itself; the downstream scaffolded code has its own framework dependencies (LeRobot, Isaac Lab, MuJoCo, etc.) which the scaffold step pulls in as needed.

**Claude Code**:

```bash
git clone https://github.com/DhyutiLABS/DhyutimaanRobotics.git
mkdir -p ~/.claude/skills
cp -r DhyutimaanRobotics/skills/* ~/.claude/skills/
```

Then start a Claude Code session and the four skills auto-load.

**Claude.ai**:

Reference each `SKILL.md` directly in conversation, or upload the bundle's tarball and let Claude unpack it. The scaffold step depends on file-creation support being enabled.

**Cursor / Google Antigravity**:

Load the relevant `SKILL.md` as a rules / system file. The pipeline contract is identical.

## Quickstart

```text
You: I want to compare diffusion policy vs ACT for bimanual cloth folding on
     LeRobot SO-100s. Indian context.
Claude: [runs literature-survey-robotics] → robotics-knowledge-base.md
You: Write the spec.
Claude: [runs robotics-problem-spec] → problem-spec.md
You: Scaffold it.
Claude: [runs robotics-scaffold] → robotics_run/ + verification.json
You: [trains] Did it work?
Claude: [runs robotics-analysis-report] → analysis-report.md
```

See `QUICKSTART.md` for the long form and `examples/` for fully worked artifacts.

## What this bundle is for

- **Robot learning**: imitation (BC, ACT, diffusion policy), RL (PPO, SAC, DreamerV3), VLA finetunes (OpenVLA, RDT-1B, GR00T, π0/π0.5)
- **Simulation**: Isaac Sim/Lab, MuJoCo MJX, Genesis, Habitat, ManiSkill3, RoboSuite, PyBullet, differentiable simulators (Brax, Warp, dflex)
- **Sensor modelling**: RGB, depth, LiDAR (mechanical + solid-state), IMU, F/T, tactile (DIGIT, GelSight, ReSkin, AnySkin), event cameras
- **Programmable robots**: ROS2 / MoveIt2, LeRobot, Crazyswarm2, Nav2
- **Multi-agent / swarm / hive-mind**: MAPPO, QMIX, decentralized POMDP, stigmergic, formation, consensus
- **Multi-task & compositional**: skill chaining, hierarchical policies, language-as-glue, LLM-as-planner
- **Sim-to-real and real-to-sim**: domain randomization, system ID, 3DGS-to-sim, residual sim-to-real
- **Hardware validation** with cost-efficient paths (LeRobot SO-100/SO-101, Crazyflie, TurtleBot, Jetson Orin)

## Three non-negotiable methodological commitments

Inherited from DhyutimaanPI and carried across the family:

1. **Falsifiable hypotheses** — every spec must state hypotheses as *intervention + metric + threshold + eval split*
2. **Reference / baseline mandatory** — established benchmark (LIBERO, ManiSkill, CALVIN, Meta-World, etc.) with an OOD split, or a written custom protocol with both
3. **Adversarial post-hoc analysis** — the analysis skill is suspicious by default

## Robotics-specific commitments

- **In-distribution-only evaluation is rejected** at the spec stage. Every spec must define at least one OOD split.
- **Sim and real results are reported separately**, never averaged.
- **Cost is first-class.** Every spec that touches hardware quotes the BOM in USD (and INR when Indian context is in scope).
- **Safety envelope is mandatory** for any work involving real robots — workspace, joint, F/T caps, e-stop, pre-run checklist.
- **Runtime / deployment evaluation** is required for any deployment claim — latency, control rate, memory, power.
- **Ablation matrix** is mandatory — every hypothesis maps to a specific cell in a 2-D or 3-D cross-product of design choices.
- **Frameworks are wrapped, not reimplemented** (LeRobot, Isaac Lab, MuJoCo, ManiSkill, robomimic, MARLlib, Crazyswarm2).

## Indian context (trigger word)

When the user says "Indian context" (or unambiguous equivalents), the bundle shifts framing:

- Source list expands to include IISc RBCCPS, IIIT Hyderabad RRC, IIT robotics groups, CAIR/DRDO, ARTPARK, TIH/iHub network, ANRF/DST/MeitY funded work
- Hardware defaults shift toward LeRobot SO-100, UR5e, Unitree Go2, Crazyflie, TurtleBot, Jetson Orin Nano/NX — import-realistic for Indian labs
- Environmental robustness (monsoon, dust, heat, glare) is promoted to a first-class evaluation condition
- Deployment domains prioritized: agri-robotics, healthcare and ASHA-worker support, last-mile, traffic-aware autonomy
- INR-equivalent pricing reported alongside USD

If "Indian context" is **not** triggered, none of this framing is imported — it would be noise.

## Repository layout

```
DhyutimaanRobotics/
├── README.md              (this file)
├── AGENTS.md              (cross-IDE pointer: Claude Code, Claude.ai, Cursor, Antigravity)
├── QUICKSTART.md          (how to use the bundle in one page)
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE                (MIT)
├── CITATION.cff
├── .zenodo.json           (Zenodo DOI integration)
├── .gitignore
├── docs/
│   └── design.md          (design commitments and decisions)
├── examples/              (worked-example artifacts)
│   ├── README.md
│   ├── example-knowledge-base-stub.md
│   ├── example-spec-cloth-folding.md
│   ├── example-spec-swarm-coverage.md
│   └── example-analysis-report-stub.md
└── skills/
    ├── literature-survey-robotics/SKILL.md
    ├── robotics-problem-spec/SKILL.md
    ├── robotics-scaffold/
    │   ├── SKILL.md
    │   └── references/
    │       └── verification.schema.json
    └── robotics-analysis-report/SKILL.md
```

## Hardware & runtime targets

- **Primary runtime**: Claude Code (agentic skill execution)
- **Fallback**: Claude.ai, Jupyter notebooks
- **Default development hardware**: Apple Silicon (M-series) MacBook Pro with MPS backend
- **Default deployment hardware**: Jetson Orin Nano / Orin NX for low-cost; CUDA workstation when Isaac Lab / ManiSkill / VLAs are involved

## Status

This bundle is part of the DhyutimaanRobotics **v0.1.0 initial release** — scaffold-complete, pre-empirical. Real experimental results and a longer technical report will follow. See `CHANGELOG.md`.

## Contributing

See `CONTRIBUTING.md`. The methodological commitments above are non-negotiable; everything else is open to PRs.

## Citation

If you use DhyutimaanRobotics, please cite it via the `CITATION.cff` in this repo. A Zenodo DOI will be minted at v1.0.0.

## License

MIT — see `LICENSE`.
