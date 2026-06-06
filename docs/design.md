# DhyutimaanRobotics — Design Notes

This document records the design choices behind the bundle. It is the place to look when you want to understand *why* a SKILL.md says what it says.

## Why four skills, in this order

The bundle inherits the family contract from DhyutimaanPI:

1. **Survey** before specification — a problem framed without grounding in prior art produces hypotheses that have already been refuted.
2. **Spec** before scaffolding — code written without a falsifiable hypothesis is decoration.
3. **Scaffold** before analysis — analysis without a `verification.json` is editorial, not adversarial.
4. **Analysis** as a separate, adversarial agent — the writer of the code is the wrong reader of its outputs.

Each artifact name is a contract. Rename anything and downstream skills break.

## Why robotics needs more than the PINN contract

PINN specs have a small set of knobs: PDE, BCs, architecture, optimizer. Robotics specs have many more: task, robot, sensors, environment, simulator, data pipeline, policy class, training algorithm, sim-to-real strategy, deployment hardware, safety envelope, eval protocol. DhyutimaanRobotics adds three mandatory sections that PINN doesn't need:

- **Safety envelope (section 11)** — workspace, joint, F/T caps; e-stop topology; pre-run checklist. Mandatory for any hardware work. The reason is brutal: a learned policy will eventually command a singularity, a self-collision, or a flailing motion, and the safety envelope is what stops the lab from burning.
- **Runtime / deployment evaluation (section 12)** — latency, control rate, memory, power. Robotics is the rare ML field where the eval-time and deployment-time computers are different machines. Pretending otherwise produces sim-only papers dressed up as deployable systems.
- **Ablation matrix (section 14)** — the cross-product of design choices each hypothesis maps to. Without this, "compositional innovation" is a slogan; with it, the matrix makes the cross-product visible and the analysis can report per-cell.

## Why the verification.json schema is literal

The PINN bundle's contract is documented in prose. Robotics outputs have many more shapes (per-split eval results, per-cell ablation, runtime stats, safety incidents, hardware-validation deltas, provenance), and free-form contracts erode silently. The literal JSON Schema at `skills/robotics-scaffold/references/verification.schema.json` makes it impossible for the scaffold to silently emit a malformed file — the harness validates before exit.

## Why frameworks are wrapped, not reimplemented

The bundle wraps LeRobot, Isaac Lab, MuJoCo MJX, ManiSkill3, RoboSuite, robomimic, MARLlib, Crazyswarm2, OpenVLA. The value-add is not a parallel implementation of ACT or PPO; it is the spec-grounded glue, the verification harness, the safety harness, and the analysis-ready outputs. Reimplementing the policy code would (a) lose framework community support, (b) introduce bugs the upstream maintainers have already fixed, (c) make comparisons to published results harder.

There is one explicit exception: when the spec calls for a method that has no good open-source implementation, the scaffold builds a minimal version and **flags this in section 17 of the spec for OSS contribution**. The bundle treats these as research dividends to ship back.

## Why "Indian context" is a trigger word, not a flag

The user asked for an Indian-context lens as an explicit trigger. The bundle treats it that way: when the phrase appears, the survey shifts source list (IISc, IIT, IIIT, CAIR, ARTPARK, TIH/iHub, ANRF/DST/MeitY funded projects), hardware defaults (LeRobot SO-100, Unitree Go2, Crazyflie, Jetson Orin), deployment domains (agri-robotics, healthcare and ASHA-worker support, last-mile, monsoon/dust/heat outdoor), and quotes INR pricing alongside USD. When the phrase does not appear, none of this framing imports — it would be noise. This is the same shape used by the wider family for context-shifting.

## Why the analysis skill is adversarial by default

Robotics over-claims in three predictable ways:

1. **Headline in-distribution numbers** with OOD splits hidden in the appendix.
2. **Sim-to-real gaps reported as small** when the sim was tuned until it matched.
3. **Single-seed wins reported as headline results.**

The analysis skill is structured to surface all three. Section 4 demands the OOD number alongside the in-distribution number. Section 7 demands per-split sim-to-real breakdowns and flags identical-classifier-or-not. Section 15 demands the seed manifest and per-seed dispersion. The "what this run does NOT tell us" section (16) is mandatory and never empty.

## Cross-bundle synergies

The bundle names three real connection points to siblings:

- **DhyutimaanCV** — for real-to-sim via 3D Gaussian Splatting and NeRF, for DUSt3R/MASt3R/VGGT as perception frontends, for world-model evaluation
- **DhyutimaanForensics** — for data hygiene on scraped or generated demonstration corpora (synthetic / edited frames, C2PA provenance, detecting AI-augmented teleop)
- **DhyutimaanPI** — for residual physics models, soft-body and contact dynamics with PINN-learned components, differentiable simulation of governing equations

These are not hypothetical. Each shows up as a concrete extension in worked examples.

## What the bundle deliberately does not do

- It does not pick the "best" robot, policy class, or simulator. It surfaces tradeoffs and lets the spec stage make the choice.
- It does not write deployment code beyond a scaffold. Production deployment is its own discipline.
- It does not provide pretrained checkpoints. The bundle is a research-pipeline tool, not a model zoo.
- It does not run continuous integration on the scaffolded code. The scaffold's smoke test is the closest thing, and is the responsibility of the downstream consumer.
