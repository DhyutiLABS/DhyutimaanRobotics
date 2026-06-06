# Changelog

All notable changes to DhyutimaanRobotics are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] — 2026-06-02

Initial release. Scaffold-complete, pre-empirical. Real experimental results and an extended technical report will follow.

### Added

- Four-skill pipeline mirroring the DhyutimaanPI / CV / Forensics contract:
  - `literature-survey-robotics` — produces `robotics-knowledge-base.md`
  - `robotics-problem-spec` — produces `problem-spec.md`
  - `robotics-scaffold` — produces a runnable codebase + `outputs/verification.json`
  - `robotics-analysis-report` — produces `analysis-report.md`
- Literal JSON Schema for the inter-agent contract at `skills/robotics-scaffold/references/verification.schema.json`.
- Three non-negotiable methodological commitments inherited from the family: falsifiable hypotheses, mandatory reference / OOD evaluation, adversarial post-hoc analysis.
- Robotics-specific commitments: in-distribution-only evaluation rejected at spec stage; sim and real reported separately; cost first-class with USD + INR (when Indian context is in scope); frameworks wrapped (LeRobot, Isaac Lab, MuJoCo MJX, ManiSkill3, RoboSuite, robomimic, MARLlib, Crazyswarm2, OpenVLA) rather than reimplemented.
- Mandatory spec sections for hardware work: safety envelope (workspace, joint, F/T caps, e-stop topology, human-presence handling, pre-run checklist), runtime / deployment evaluation (latency budget, control rate, memory, power, anomaly detection), ablation matrix (2-D or 3-D cross-product of design choices linked to hypotheses).
- Provenance block in `verification.json`: git sha + dirty flag, config hash, dataset hash, env versions (python / torch / cuda / os), seed manifest, timestamps.
- Cross-bundle handoffs section: DhyutimaanCV (real-to-sim via 3DGS / scene reconstruction, perception frontends), DhyutimaanForensics (data hygiene on demonstration corpora), DhyutimaanPI (residual physics, soft-body / contact PINNs, differentiable simulation).
- "Indian context" trigger word — shifts source list (IISc, IIT, IIIT, CAIR, ARTPARK, TIH/iHub, ANRF/DST/MeitY), hardware defaults (LeRobot SO-100, Unitree Go2, Crazyflie, Jetson Orin), deployment domains (agri-robotics, healthcare, last-mile, monsoon/dust), and quotes INR pricing alongside USD.
- Two worked examples in the problem-spec skill: bimanual cloth folding on LeRobot SO-100s (Indian context) and decentralized aerial swarm coverage on Crazyflies.
- Standalone `examples/` directory with rendered walkthrough artifacts.
- `docs/` directory with bundle design notes and method commitments.
- Top-level packaging: `README.md`, `AGENTS.md`, `QUICKSTART.md`, `CITATION.cff`, `.zenodo.json`, `LICENSE` (MIT), `CONTRIBUTING.md`, `.gitignore`, `CHANGELOG.md`.

### Known limitations

- No empirical results yet. The bundle is scaffold-complete.
- The `.skill` packaging path for ClawHub is not yet built; only the full-bundle tarball is shipped.
- Sensor-model libraries for tactile and event cameras are referenced but not yet implemented as reusable modules.

[0.1.0]: https://github.com/DhyutiLABS/DhyutimaanRobotics/releases/tag/v0.1.0
