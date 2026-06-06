---
name: robotics-problem-spec
description: Turn an informal description of a robotics problem (task, robot, sensors, environment, data, goals) into a structured, falsifiable problem specification that downstream scaffolding and analysis agents can act on. Use this skill whenever the user wants to set up a robot-learning or robot-AI study, asks to "frame", "specify", "draft", or "set up" a robotics problem, mentions a task they want a robot to learn (manipulation, locomotion, navigation, grasping, swarm formation, multi-task chaining), or hands over a literature-survey knowledge base and asks "what should we try?". Also trigger for sim-to-real studies, sensor-modelling questions, multi-agent / hive-mind / swarm coordination problems, imitation learning setups, RL setups, VLA fine-tunes, and ROS2/LeRobot/Isaac Lab/MuJoCo studies. The output is a markdown problem-spec document that the robotics-scaffold skill consumes as input.
---

# Robotics Problem Spec

This skill turns a fuzzy "I want to teach a robot X" request into a concrete, machine-readable problem spec. The spec is the contract: every downstream agent (scaffolding, training, analysis, reporting) reads it and acts on its fields. Vague specs produce vague code and useless analyses, so the work here is to *force* precision early — even at the cost of asking clarifying questions or stating assumptions explicitly.

Robotics specs are harder than PINN specs because the system has many more knobs: task, robot, sensors, environment, simulator, data pipeline, policy class, training algorithm, sim-to-real strategy, evaluation protocol. The spec must pin them all down or explicitly mark them out of scope.

## When to use this skill

Trigger this skill when:

- The user wants to set up a robotics problem, even casually ("let's try diffusion policy on cloth folding")
- The user has a literature-survey knowledge base and asks what to try next
- The user is unclear on a task setup and wants help framing it
- A previous spec needs revision (new sensors, new robot, different sim, new hypothesis)
- The user mentions imitation learning, BC, diffusion policy, ACT, RL, VLA, sim-to-real, real-to-sim, swarm coordination, multi-agent, multi-task chaining, sensor fusion, tactile manipulation, navigation, grasping, or any task setup

Do *not* trigger for pure literature questions, pure implementation questions on an already-specified problem, or analysis of completed runs. Those are different skills.

## Output: the problem spec document

Always produce a single markdown file named `problem-spec.md` with the following exact section structure. Downstream skills parse these headers, so do not rename or reorder them.

```markdown
# Robotics Problem Spec: <short name>

## 1. Problem statement
One paragraph in plain language. What task, on what robot, in what environment, evaluated how, and why this matters.

## 2. Task definition
- Task family (e.g., tabletop manipulation, mobile manipulation, locomotion, navigation, aerial swarm, bimanual)
- Action space (joint positions / end-effector deltas / torques / velocity twists; rate)
- Observation space (RGB, depth, joint state, F/T, tactile, LiDAR; rates and resolutions)
- Episode length and termination conditions
- Reward / success criterion (binary success? graded reward? task-specific metric?)

## 3. Robot platform(s)
- Primary platform (e.g., Franka Panda, UR5e, LeRobot SO-100, Unitree Go2, Crazyflie 2.1)
- DOF, payload, reach, control interface
- Cost (USD, and INR if Indian context is in scope)
- Open-source alternative if primary is expensive, with the tradeoff explicitly stated
- Number of robots (for multi-agent / swarm)

## 4. Sensor stack and sensor models
For each sensor:
- Model (e.g., RealSense D435i, Velodyne VLP-16, DIGIT, IMU)
- Modality and rate
- Intrinsics source (factory / re-calibrated; if re-calibrated, the procedure)
- Extrinsic to robot base (how it will be measured: hand-eye calibration, AprilTag rig, mocap, manual)
- Noise / artifact model used in sim (analytic / ray-traced / learned / none); name the source for any learned model
- Failure modes the model does NOT capture (e.g., motion-blur on rolling-shutter, LiDAR returns from glass/water, IMU bias drift on long episodes, tactile decalibration over hours, monsoon water-on-lens)
For multi-sensor setups, note synchronization strategy (hardware trigger / PTP / software stamping) and worst-case time skew assumption.
Calibration is a *procedure*, not an assumption: if the policy depends on extrinsics being within X mm / X° to work, write down X and how it will be verified.

## 5. Environment and simulator
- Simulator (Isaac Sim/Lab, MuJoCo MJX, Genesis, Gazebo, PyBullet, Habitat, RoboSuite, ManiSkill, RoboCasa)
- Scene assets (procedural / curated / scanned)
- Physics fidelity assumptions (rigid / soft / fluid / cloth / granular)
- Domain randomization plan (which params, distribution, schedule)
- Sim-to-real strategy (DR / system ID / residual / real-to-sim / none)
- Real-world environment if applicable (lab, monsoon/dust outdoor, agricultural field)

## 6. Data
- Source (teleop, kinesthetic, play, scripted, generated, internet video, existing dataset)
- Existing dataset (if any): name, size, license, modality, splits
- Teleoperation rig (if collecting new data): leader-follower (SO-100 leader, ALOHA puppet), VR (Quest 3 + WebXR / Open-TeleVision), Gello, 3D mouse, joystick, kinesthetic. Note operator count and inter-operator policy (single operator vs round-robin).
- Collection plan (if new): number of demonstrations, operators, scene variations, demonstrations per scene, time budget
- **Demonstration quality audit** before training: operator success rate on the recording, action-trajectory smoothness, time-to-completion variance, inter-operator divergence. If failure-recovery demonstrations are deliberately included, say so.
- Preprocessing (action chunking, image augmentation, normalization, action filtering)
- Train/val/eval splits — including OOD / generalization splits
- Internet-video / human-video augmentation (UniPi, Vid2Robot, R3M, VC-1) if used — note the gap between human-embodiment and robot-embodiment

## 7. Policy and training plan
- Policy class (BC, ACT, diffusion policy, VLA finetune, PPO, SAC, DreamerV3, hierarchical, MoE)
- Architecture (backbone, conditioning, history length, prediction horizon, ensemble)
- Training stack (LeRobot, robomimic, robosuite, Isaac Lab, stable-baselines3, RSL-RL, custom)
- Training compute (Apple Silicon MPS, single CUDA GPU, multi-GPU)
- Wall-clock budget and approximate iterations / env-steps; estimated GPU-hours
- **Deployment compute & latency budget** (separate from training): target hardware (Jetson Orin Nano/NX/AGX, Hailo-8, Coral, x86), allowed inference latency per action (ms), control-rate Hz, on-device memory ceiling, power envelope (W) where it matters (battery-powered platforms, agri robots, drones)
- Uncertainty / anomaly detection at runtime (if any): ensemble disagreement, energy/score thresholds, classifier head, abstention policy

## 8. Hypotheses (falsifiable)
2–5 hypotheses, each phrased so it can be confirmed or refuted by a specific measurement.
Bad: "the policy will work well."
Good: "ACT trained on 50 SO-100 demonstrations achieves ≥70% success on the in-distribution test set and ≥30% on the sleeve-color-OOD set, beating BC by ≥20 percentage points on the OOD set."

## 9. Evaluation protocol and benchmarks
- Benchmark (LIBERO, ManiSkill, CALVIN, RLBench, Meta-World, BEHAVIOR, Habitat, custom)
- Metrics (success rate, completion time, normalized return, SPL for navigation, swarm coverage, formation error, etc.)
- Eval splits: in-distribution, compositional, OOD-on-X, OOD-on-Y
- Number of eval seeds / rollouts
- Statistical reporting (mean ± std over seeds, stratified bootstrap CI)

## 10. Hardware validation plan (cost-efficient)
If the work will be validated on real hardware, specify:
- Which subset of hypotheses will be tested on hardware (typically a small, decisive subset)
- The minimum hardware bill of materials with prices
- The validation protocol (number of rollouts, scene variations, success criterion)
- A clear "cheap-first" path: which experiments can be run on LeRobot/Crazyflie/TurtleBot/printed parts before any spend on Franka/UR/Spot
If no hardware validation is planned, state so explicitly with the resulting caveat on claims.

## 11. Safety envelope (mandatory if any real hardware is involved)
Concrete, enforced limits, not aspirations:
- Workspace bounds (XYZ box, or named region) and what enforces them (controller clamp, watchdog, software cage)
- Joint position / velocity / torque limits per axis (or per joint group)
- End-effector force/torque caps and the failsafe behavior on breach
- E-stop topology (hardware button, software trigger, watchdog timer); recovery procedure
- Human-presence handling (area separation, light-curtain, mocap-based exclusion, ArUco apron, none)
- For mobile platforms: max speed in cluttered area, emergency-stop distance, geofence
- For aerial: tether, net, maximum altitude, RTL behavior, geofence
- Pre-flight / pre-run checklist (calibration check, communication test, dry-run)
- Logging policy on incidents (every safety-limit breach gets a row in `outputs/safety_log.csv`)
If no hardware is involved, write "N/A — sim only" and accept the resulting limit on deployment claims.

## 12. Runtime / deployment evaluation
What the policy must satisfy *as a deployable system*, separate from policy-quality success rate:
- Inference latency budget per action (target ms, max ms) on the deployment hardware
- Control rate Hz, jitter tolerance, and dropped-frame handling
- Memory ceiling and start-up time
- Power envelope (W) for battery-powered platforms
- Anomaly / OOD detection at runtime: method (ensemble disagreement, energy score, classifier head, none) and abstention / fallback behavior
- Graceful-degradation behavior under sensor dropout (single camera fails: does the policy halt, retry, hand over?)
If this section is "N/A — algorithmic study only", say so; do not silently let inference-time claims into the report.

## 13. Success criteria
Specific numbers. E.g., "≥75% success on 50 rollouts of LIBERO-Object with action-chunked diffusion policy, evaluated on 3 seeds, with CI not crossing 0.65."

## 14. Ablation matrix (mandatory)
The cross-product of design choices the run will test. A table or short list, e.g.:
| Factor | Levels |
|---|---|
| Policy | ACT, diffusion policy |
| Action chunk size | 8, 16 |
| Wrist-cam | on, off |
| Demo budget | 30, 100 |

State which cells the run will actually evaluate (often a Latin square or a 2-D sweep) — not every cell needs to be run, but the chosen subset must be principled and named. Hypotheses in section 9 should map cleanly to specific cells / contrasts in this matrix.

## 15. Known failure modes to watch for
Robotics-specific things the analysis agent should explicitly check (BC compounding error, reward hacking, sim-to-real gap on contact, calibration drift, distribution shift on lighting/texture/clutter, exploration collapse, swarm deadlock, communication-bandwidth-induced failure, language-conditioning collapse, ensemble agreement under OOD, etc.).

## 16. Combinatorial / compositional extensions (deferred but named)
If the user identified compositional opportunities in the literature survey, list 2–4 here as deferred extensions: explicit (method + sensor + task) combinations that follow naturally from the main study but are out of scope for this spec.

## 17. Open-source capability gaps to build (if any)
If executing this spec requires building open-source capability not currently available (a sensor model, a real-to-sim tool, a swarm controller, a benchmark fork, a teleop rig recipe), list each here with a one-line scope statement.

## 18. Cross-bundle handoffs (if any)
Where this spec touches sibling Dhyutimaan bundles:
- DhyutimaanCV — for real-to-sim via 3D Gaussian Splatting / scene reconstruction; for visual perception modules
- DhyutimaanForensics — for data hygiene on demonstration corpora (synthetic/edited frames, watermark/C2PA provenance) when datasets are scraped
- DhyutimaanPI — for residual physics models, soft-body dynamics priors, contact models with PINN-learned components

## 19. Out of scope
What we are explicitly NOT doing in this iteration.
```

## Workflow

Follow these steps in order. Do not skip ahead.

### Step 1: Establish the problem

Read the conversation and any uploaded `robotics-knowledge-base.md`. If any of the following are missing, ask the user — but ask in a single batched question, not one at a time:

- The task (concrete enough that "did it work?" has a yes/no answer)
- The robot platform (or at least the constraints: budget, indoor/outdoor, number of arms, mobility)
- The sensor stack
- The simulator / environment (or whether this is hardware-first)
- The data source
- Whether real hardware will be used and what the budget is
- Whether "Indian context" framing applies (cost, environment, deployment domain)

If the user is exploring and doesn't know yet ("I want to try a robot learning project"), suggest 2–4 canonical entry-points with their tradeoffs and let them pick:

- **LeRobot SO-100 + ACT/diffusion policy on a tabletop pick-and-place** — cheap (~$300–400/arm), full open-source stack, runnable on Apple Silicon MPS, well-documented.
- **MuJoCo MJX + PPO for a Unitree-class quadruped locomotion** — sim-only first, GPU-accelerated, validated lineage (RSL-RL, Isaac Lab parallel).
- **Habitat-Lab + a navigation policy on HM3D** — pure sim, well-benchmarked, good for sensor fusion and VLN.
- **Crazyswarm + Crazyflies for a small-swarm formation control study** — cheap (~$200/quad), gives a real multi-agent platform.
- **LIBERO + diffusion policy / VLA finetune** — pure sim, current SOTA benchmark for imitation in tabletop tasks.
- **ManiSkill3 + RL for a contact-rich manipulation task** — GPU-parallel, modern, broad task suite.

### Step 2: Pin down the evaluation protocol — before anything else

This is the single most leverage-rich decision in robotics specs. Without a clear eval protocol:

- The analysis agent cannot tell training success from confident overfitting
- Hypotheses become unfalsifiable
- "Did it work?" has no answer

Prefer in this order:

1. **An established benchmark with a defined eval protocol** (LIBERO, ManiSkill, CALVIN, RLBench, Meta-World, BEHAVIOR, Habitat, SMACv2 for MARL, etc.). Use the standard splits and metrics so results are comparable.
2. **A custom task with a written eval protocol** — number of rollouts, seeds, scene variations, success criterion, and what "OOD" means precisely (which factor varies, by how much).
3. **Hardware-only evaluation** — only when sim doesn't represent the task (e.g., specific deformables or specific real-world conditions). Specify the rollout count and scene variations.

Whatever is chosen, **demand an OOD split**. In-distribution-only evaluation is the single most common form of robotics over-claiming.

### Step 3: Pin down the data plan

Robot data is expensive. Decide explicitly:

- Is there an existing dataset that fits (Open-X, DROID, Bridge, LIBERO data, LeRobot Hub datasets)? If so, use it.
- If not, how many demonstrations will be collected, by whom, with what teleop rig, over how many scenes?
- What's the minimum dataset size for the headline hypothesis? Cite scaling-law evidence from the survey if possible.

If the user proposes a new dataset of <20 demonstrations, push back unless the task is trivially scripted.

### Step 4: Propose policy and training plan

Default starting points (the user can override):

- **Tabletop imitation, single arm**: ACT or diffusion policy, RGB + proprioception, 30–100 demonstrations, action chunking (h=8 for ACT, 16 for diffusion), AdamW with cosine schedule, 50k–100k steps on MPS or single GPU. Use LeRobot if SO-100 hardware; robomimic if RoboMimic data.
- **Sim-to-real locomotion**: PPO with RSL-RL or stable-baselines3 in Isaac Lab or MuJoCo MJX, massively parallel (≥4096 envs in MJX), aggressive domain randomization on mass, friction, motor delay, terrain.
- **Sim-to-real manipulation with contact**: ManiSkill3 or RoboSuite, PPO with privileged-teacher → student distillation, or diffusion policy with real teleop data + sim-augmentation.
- **Multi-task imitation**: VLA finetune (OpenVLA or RDT-1B) on a curated dataset, or diffusion policy with language conditioning. Pre-trained backbone, LoRA finetune to keep compute reasonable.
- **Swarm coordination (sim)**: MAPPO or QMIX on SMACv2 / MPE / Crazyswarm-sim; or pheromone/Reynolds-based controllers for emergent baselines.
- **Aerial swarm (hardware)**: Crazyflies + Crazyswarm + lighthouse-or-mocap localization, decentralized controllers, formation or coverage tasks.

Loss / reward weighting and hyperparameters: start with sensible defaults and flag them as candidates for examination in analysis. If the user has read a paper that argues for a specific choice, surface it as a hypothesis (section 9) rather than baking it in.

### Step 5: Draft falsifiable hypotheses

This is where the skill earns its keep. Push back if the user gives a vague hypothesis. Each hypothesis must specify:

- The intervention or comparison (what changes)
- The metric (what we measure)
- The threshold or direction (what counts as confirmation)
- The eval split it applies to (in-dist? OOD-on-X? cross-platform?)

Examples of well-formed hypotheses:

- "On LIBERO-Object, diffusion policy with action-chunking h=16 achieves success ≥0.75 on a 50-rollout × 3-seed eval, beating ACT (h=8) by ≥10 percentage points."
- "ACT trained on 100 SO-100 demonstrations transfers to a *new room with different lighting and background clutter* with success degradation of ≤25 percentage points, where vanilla BC degrades by ≥45."
- "Adding tactile (AnySkin) to the observation reduces failure rate on the slippery-cup pick task by ≥30% versus vision-only, at 50 rollouts × 3 seeds."
- "A Crazyflie swarm of 5 agents trained with MAPPO achieves coverage of ≥85% of an 8m² arena within 60s, with hardware-validated transfer that's no worse than 15 percentage points below sim."

Examples that need rewriting:

- "The VLA will generalize" → no metric, no threshold, no split.
- "Diffusion policy beats ACT" → too broad, on what task, with what data budget.

### Step 6: Specify the safety envelope (mandatory if hardware is in scope)

If real hardware is involved at any stage, write section 11 of the spec with concrete numbers:

- Workspace box / region and what enforces it
- Joint pos/vel/torque caps and F/T caps
- E-stop topology and recovery procedure
- Human-presence handling
- Pre-run checklist
- Logging policy for safety-limit breaches

Be conservative — never write a safety envelope that defaults to "rely on the policy". Hardware safety is enforced *outside* the policy.

### Step 7: Specify the runtime / deployment evaluation (mandatory if a deployment claim is being made)

If the work claims deployability, write section 12 with concrete numbers: target hardware, latency budget, control rate, memory, power. Add a runtime anomaly / OOD detection plan if the policy will see new conditions on deployment. If this is a pure algorithmic study, state so explicitly — don't quietly let inference-time claims slip into the analysis.

### Step 8: Design the ablation matrix

Before the user signs off, force a 2-D or 3-D ablation matrix in section 14. Each headline hypothesis must map cleanly to a specific contrast in this matrix. If the user can't propose one, draft a default (e.g., for IL: policy × data budget; for RL: algorithm × domain-randomization aggressiveness; for swarm: agent count × communication realism).

This is where compositional innovation actually shows up: the matrix makes the cross-product of choices visible, and the analysis skill can later report cell-by-cell.

### Step 9: Specify known failure modes to watch for

This feeds directly into the analysis skill. Typical entries:

- **Imitation (BC, ACT, diffusion)**: compounding error / covariate shift; demonstration noise dominating signal; over-smoothed actions; failure on long-horizon segments.
- **RL**: reward hacking; exploration collapse; sim-to-real gap on contact; brittle reset behavior.
- **VLA finetuning**: catastrophic forgetting; language conditioning being ignored (action-only mode collapse); compute blowup.
- **Multi-agent / swarm**: deadlock; communication-bandwidth-induced failure under realistic radio models; non-stationary co-training instability; sim-to-real transfer worse than single-agent; role collapse to homogeneous behavior.
- **Sensor fusion**: one modality dominating (visual-priors-eat-tactile); calibration drift breaking the policy silently; sync errors at long horizons.
- **Sim-to-real**: out-of-distribution physics (mass, friction, restitution); rendering gap; latency model wrong; sensor-noise model wrong.
- **Runtime**: latency spikes causing dropped control cycles; anomaly-detector false alarms; sensor dropout silently degrading performance.
- **Outdoor / Indian conditions (if in scope)**: monsoon water on lenses, dust on LiDAR, glare, heat-induced sensor drift, GPS denial in dense urban / agricultural canopy.

### Step 10: Specify the hardware validation plan if applicable

If real hardware is in scope, write a separate **cost-efficient validation plan**:

- Which 1–2 hypotheses are the decisive ones to test on hardware (the rest can stay in sim)
- The minimum BOM with prices (e.g., 2× SO-100 ≈ $700, RealSense D435i ≈ $300, Jetson Orin Nano dev kit ≈ $500, total under $1500 for a bimanual imitation setup)
- The number of rollouts and the eval-stratification
- A "cheap-first" ordering so any blockers surface early
- If "Indian context" is in scope, comment on import availability and INR pricing

### Step 11: Note compositional extensions and OSS gaps

If the survey identified compositional opportunities or OSS gaps, name them in sections 16–17 of the spec — even if they're explicitly out of scope for this iteration. This keeps the research arc visible and lets the user pull them into the next spec.

### Step 12: Write out the spec and confirm

Write `problem-spec.md` to the working directory. Summarize for the user in 6–10 lines covering: task, platform, data plan, eval protocol, headline hypothesis, ablation matrix shape, safety envelope (if hw), hardware validation envelope, and the most important out-of-scope item. Ask if anything should change before scaffolding begins.

## A worked example

User says: *"Let's do bimanual cloth folding on LeRobot SO-100s. I want to compare diffusion policy with ACT. Indian context — keep it cheap and use the local lab."*

The skill should:

1. Task: bimanual cloth folding (a single 50cm × 50cm hand towel) — pick from flat, fold once along the long axis, stack.
2. Robots: 2× LeRobot SO-101 arms (~$400 each, importable to India via standard channels; ~₹70k total for the pair). Add a static RealSense D435i (~$300, ~₹30k) overhead.
3. Sensors: 2× wrist cameras (existing SO-101 wrist cams) + 1× overhead RealSense RGB-D, 30 Hz; joint positions at 50 Hz.
4. Sim: skip sim — cloth in sim is its own can of worms; go data-driven from the start. Note this in section 5 and section 19.
5. Data: 100 teleoperated demonstrations on 4 cloth textures, 3 lighting conditions. ~3 hours of operator time.
6. Policy: LeRobot ACT vs LeRobot diffusion policy; both with action chunking; train on MPS or single GPU.
7. Headline hypothesis: "On a held-out 30-rollout eval with one new cloth texture and one new lighting condition, diffusion policy achieves ≥40% success and beats ACT by ≥15 percentage points."
8. Eval: 30 rollouts × 3 seeds per policy, stratified across the 2 OOD conditions; success = cloth ends folded along long axis with no corner more than 5cm displaced.
9. Failure modes: cloth-in-the-air singularities (vision occlusion), wrist-cam pinhole issues with shiny cloth, action-chunk-too-short for unfold-and-flatten subphase, demonstration inconsistency between operators.
10. Hardware validation: this *is* the hardware study; sim isn't being used. Total BOM ≈ ₹100k–120k including arms, cameras, and a workstation upgrade if needed.
11. OSS gap: there is no clean LeRobot-native cloth-folding dataset; this spec produces one and should ship it back to the LeRobot Hub.
12. Out of scope: multi-cloth handling, folding sequences longer than 2 folds, garments with sleeves.

Write the spec, confirm with the user, hand off.

## A second worked example — swarm

User says: *"I want to study decentralized coverage with a small drone swarm. Cheap. Indian context. I have a netted indoor space."*

The skill should:

1. Task: decentralized coverage of an 8m × 5m × 2.5m netted indoor volume by N ∈ {3, 5, 8} drones; success = ≥85% volumetric coverage in ≤120 s with no inter-agent collisions.
2. Robots: Crazyflie 2.1 quadrotors (~$200/drone, importable; ~₹18k/drone). Total ≤ ₹150k for 8 drones + spares.
3. Sensors: onboard IMU + flow deck + multi-ranger; external localization via Lighthouse 2 base stations (or HTC Vive Trackers) — note: extrinsic calibration of the Lighthouse rig is mandatory and procedure-defined.
4. Sim: Crazyswarm2-sim under ROS2 Humble for the training and large-scale ablations; Gazebo as alternate.
5. Data: not applicable — this is RL. Use ≥4096 parallel sim envs for MAPPO.
6. Policy: MAPPO with centralized critic, decentralized execution; small MLP per agent; comm channel of 16 floats, 10 Hz; pheromone-style stigmergic baseline as a non-learned reference.
7. Safety envelope: net-bounded volume + altitude cap 2.2 m + RTL on radio loss + e-stop on PC; battery low-voltage RTL.
8. Headline hypothesis: "MAPPO with 16-float / 10 Hz comms achieves ≥85% coverage in ≤120 s on N=5 in sim and ≥70% in hardware; pheromone baseline reaches ≥60% in sim and is the floor."
9. Ablation matrix: {N agents} × {comm bandwidth: 0, 8, 16 floats} × {communication realism: ideal, 5% loss, 20% loss} — 3 × 3 × 3 = 27 cells; run 9 chosen cells.
10. Runtime: per-drone inference on a Crazyflie radio gateway PC; <20 ms per control cycle at 100 Hz outer loop / 10 Hz comms.
11. Eval splits: in-distribution (N=5, ideal comms), OOD-N (N=3 and N=8), OOD-comm (20% loss).
12. Failure modes: deadlock at narrow regions; role collapse; sim-to-real degradation when radio packet-loss model differs from real; over-fit to net geometry; battery skew across the fleet causing asymmetric range degradation.
13. OSS gap: there is no clean public Crazyswarm-Indian-context dataset of indoor-radio loss distributions; this study could ship one.
14. Out of scope: outdoor flight, GPS-based localization, heterogeneous swarm.

Write the spec, confirm with the user, hand off.

## Anti-patterns

- **Specifying without an eval protocol.** If you can't measure success, you can't claim it.
- **In-distribution-only evaluation.** Always demand at least one OOD split.
- **Hardware claims without a safety envelope.** Section 11 is mandatory if any real robot is touched.
- **Skipping the ablation matrix.** Hypotheses without a matrix cell they map to are floating.
- **Latency / deployability claims without a runtime budget.** Section 12 is the gate.
- **Over-specifying architecture before the task is clear.** Architecture is a hypothesis.
- **Writing hypotheses that can't fail.** "The robot will learn the task" is not a hypothesis.
- **Treating sim results as if they were real.** Always make the sim/real boundary explicit.
- **Ignoring cost.** Robotics is expensive; spec the cheap path explicitly.
- **Mixing literature review into the spec.** That belongs in survey notes; the spec is operational.
- **Pretending swarms and multi-task are the same thing.** They aren't — keep the section 2 task family precise.
- **Adopting Indian-context framing cosmetically.** If it's in scope, it must change the actual platform, sensors, eval conditions, or deployment story.
- **Treating calibration as an assumption rather than a procedure.** Calibration drifts; pin down how it's verified.
- **Trusting demonstration data without an audit.** Bad demos → bad policies; the audit step is cheap insurance.

## Handoff

When the spec is written and confirmed, tell the user:

> Spec is at `problem-spec.md`. Ready for the `robotics-scaffold` skill, which will generate the implementation code from this. Do you want to proceed?

Do not invoke the next skill automatically — give the user a chance to refine.
