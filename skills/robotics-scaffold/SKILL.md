---
name: robotics-scaffold
description: Generate verifiable robotics / robot-learning implementation code from a problem-spec.md file. Use this skill whenever the user wants to implement, scaffold, or write code for a robot-learning study, asks to "build", "code up", "implement", or "set up" a robot policy, simulation, sensor model, swarm controller, or data pipeline. Also trigger when the user asks for a LeRobot training script, an Isaac Lab task, a MuJoCo MJX environment, a ROS2 node, a Crazyswarm controller, a diffusion-policy or ACT training run, a PPO/SAC setup for locomotion or manipulation, a VLA finetune, a multi-agent / hive-mind / swarm coordination implementation, a sensor-model module (depth/LiDAR/IMU/tactile), or a hardware-validation harness. Produces a self-contained, runnable codebase with a verification harness whose verification.json conforms to the inter-agent contract that robotics-analysis-report consumes.
---

# Robotics Scaffold

This skill generates working, verifiable robotics code from a `problem-spec.md`. The implementation must be runnable end-to-end on the spec's target hardware and must emit a verification harness whose output is **the non-negotiable inter-agent contract** with the analysis skill.

The default stack is chosen per task class. The skill wraps existing frameworks (LeRobot, Isaac Lab, MuJoCo MJX, ManiSkill, Habitat, Crazyswarm, robomimic) rather than reimplementing them — the value-add is the spec-grounded glue, the verification harness, and the analysis-ready outputs.

## When to use this skill

Trigger this skill when:

- The user has a `problem-spec.md` (or a clear equivalent) and wants the implementation
- The user asks to "scaffold", "implement", "build", or "code up" any robotics study
- The user wants to swap stacks on an existing problem (e.g., "give me the Isaac Lab version")
- The user wants to extend an existing setup with a specific variant (add tactile, switch to diffusion, add domain randomization, add a multi-agent baseline)

Do not trigger for problem framing (use `robotics-problem-spec`) or for analysis of already-trained models (use `robotics-analysis-report`).

## Stack selection

Pick the stack by reading the spec's section 2 (task family) and section 7 (policy and training plan). Default mapping:

| Task family | Default stack | Alternate |
|---|---|---|
| Tabletop imitation, single-arm | **LeRobot** (PyTorch) | robomimic |
| Tabletop imitation, bimanual | **LeRobot** (ACT/diffusion) | OpenPi |
| Sim manipulation, RL | **ManiSkill3** or **Isaac Lab** | RoboSuite |
| Sim manipulation, IL | **RoboSuite + robomimic** | LIBERO |
| Locomotion, sim-to-real RL | **Isaac Lab** or **MuJoCo MJX + RSL-RL** | legged_gym |
| Navigation | **Habitat-Lab** | Nav2 + Gazebo |
| Multi-agent / swarm (sim) | **PettingZoo + MARLlib / EPyMARL** | SMACv2 |
| Aerial swarm (hardware) | **Crazyswarm2** | custom MAVLink |
| VLA finetune | **OpenVLA** or **LeRobot+RDT-1B** | π0 (if released) |
| Custom physics / sim-to-real research | **MuJoCo MJX** (clean) | Genesis (newer) |
| ROS2 deployment | **ROS2 Humble + MoveIt2** | — |

For Apple Silicon (M-series MPS) — the user's known target — confirm LeRobot, robomimic, MuJoCo, and stable-baselines3 work natively; Isaac Lab and ManiSkill require CUDA, so flag if the user lacks a Linux CUDA box.

If the user has not specified, pick the default for the task family and tell them why. Offer an alternate as a second-file comparison only if the spec calls for it.

## Output structure

Generate the following file tree in the working directory. Names matter — downstream skills look for them.

```
robotics_run/
├── env/                  # Environment / task definition
│   ├── __init__.py
│   ├── task.py           # Task wrapper around the chosen sim or hardware interface
│   ├── sensors.py        # Sensor models and observation construction
│   ├── safety.py         # Safety envelope (workspace, joint, F/T caps); HW only
│   └── reward.py         # Reward / success function (or success classifier for IL)
├── policy/               # Policy and learning algorithm
│   ├── __init__.py
│   ├── model.py          # Policy architecture
│   ├── algo.py           # Training algorithm (BC, ACT, diffusion, PPO, SAC, MAPPO, etc.)
│   └── anomaly.py        # Runtime anomaly / OOD detector (if specified)
├── data/                 # Data pipeline
│   ├── __init__.py
│   ├── dataset.py        # Dataset loading, augmentation, splits (in-dist + OOD)
│   └── audit.py          # Demonstration quality audit
├── references/
│   └── verification.schema.json   # The literal JSON Schema for verification.json
├── train.py              # Training loop with logging
├── verify.py             # Verification harness — produces verification.json
├── measure_latency.py    # Deployment-hardware inference-latency benchmark
├── eval_real.py          # (only if hardware validation in spec) Real-robot eval harness
├── run.py                # Top-level entry point
├── config.yaml           # All hyperparameters from the spec, machine-readable
└── outputs/              # Created at runtime
    ├── training_log.csv  # Per-iteration metrics
    ├── eval_log.csv      # Per-eval-rollout outcomes (split, seed, cell, success, return)
    ├── safety_log.csv    # Every workspace / limit / e-stop event (HW only)
    ├── latency_log.csv   # Per-inference latency measurements
    ├── checkpoint.pt     # Final policy
    ├── verification.json # THE contract for the analysis skill
    └── plots/            # Optional: loss, success-by-split, latency CDF, trajectory visuals
```

For swarm or multi-agent specs, add `policy/comms.py` for the communication channel and `env/agents.py` for the multi-agent wrapper.

For ROS2 / hardware deployment specs, add `ros2_ws/` with the package and launch files.

For sensor-modelling deep dives, `env/sensors.py` becomes substantive — include the noise model, calibration, time-sync, and a unit test against datasheet specs.

Each file must be self-contained and runnable. Imports at the top, no hidden dependencies.

## The verification.json contract

This is the **non-negotiable inter-agent contract** between scaffold and analysis. The analysis skill assumes this exact structure. Do not deviate. A literal JSON Schema is shipped at `references/verification.schema.json` — emit and validate against it.

```json
{
  "spec_name": "<from problem-spec.md title>",
  "stack": "<lerobot | isaac_lab | mujoco_mjx | maniskill | habitat | crazyswarm | ...>",
  "run_id": "<timestamp or hash>",

  "provenance": {
    "git_sha": "<if available, else null>",
    "git_dirty": <bool>,
    "config_hash": "<sha256 of config.yaml>",
    "dataset_hash": "<sha256 of training data manifest, or null>",
    "env_python": "<e.g., 3.11.8>",
    "env_torch": "<e.g., 2.4.1>",
    "env_cuda": "<e.g., 12.4 or 'none' for MPS / CPU>",
    "env_os": "<e.g., macOS 14.5 Apple Silicon M5 Pro>",
    "seed_manifest": [<int>, <int>, ...],
    "started_at": "<ISO 8601>",
    "finished_at": "<ISO 8601>"
  },

  "training": {
    "steps": <int>,
    "wall_clock_seconds": <float>,
    "gpu_hours": <float | null>,
    "final_train_loss": <float | null>,
    "final_val_loss": <float | null>,
    "converged": <bool>,
    "notes": "<free text>"
  },

  "evaluation": {
    "splits": [
      {
        "name": "in_distribution",
        "n_rollouts": <int>,
        "n_seeds": <int>,
        "success_rate": <float>,
        "success_rate_ci95": [<float>, <float>],
        "mean_return": <float | null>,
        "mean_episode_length": <float | null>,
        "per_seed": [
          {"seed": <int>, "n": <int>, "successes": <int>, "rate": <float>}
        ],
        "ood_factor": "<e.g., 'lighting' | 'new_texture' | 'N=8 agents' | null>"
      }
      // additional OOD splits, multi-agent metrics, etc.
    ]
  },

  "ablation_cells": [
    {
      "cell_id": "<e.g., 'policy=diffusion,chunk=16,wrist=on'>",
      "factors": {"policy": "diffusion", "chunk_size": 16, "wrist_cam": "on"},
      "linked_hypothesis_ids": ["H1"],
      "split_results_ref": ["in_distribution", "ood_lighting"]
    }
  ],

  "hypotheses": [
    {
      "id": "H1",
      "statement": "<verbatim from spec section 9>",
      "intervention": "<what changed>",
      "metric": "<what was measured>",
      "threshold": "<predicted threshold>",
      "measured_value": <float>,
      "ci95_crosses_threshold": <bool>,
      "verdict": "confirmed | refuted | inconclusive",
      "confidence_note": "<single run / multi-seed / sim-only / hardware-validated / ...>"
    }
  ],

  "failure_modes_observed": [
    {
      "name": "<e.g., covariate_shift_long_horizon>",
      "evidence": "<short description with reference to log/plot>",
      "severity": "low | medium | high"
    }
  ],

  "runtime": {
    "measured": <bool>,
    "deployment_hardware": "<e.g., 'Jetson Orin Nano dev kit' | null>",
    "inference_latency_ms": {"p50": <float>, "p95": <float>, "p99": <float>},
    "control_rate_hz_achieved": <float | null>,
    "memory_peak_mb": <float | null>,
    "power_w_mean": <float | null>,
    "anomaly_detector": {
      "method": "<ensemble_disagreement | energy | classifier | none>",
      "trigger_rate_pct": <float | null>
    }
  },

  "safety": {
    "applicable": <bool>,
    "envelope_breaches": <int>,
    "breach_log": "outputs/safety_log.csv",
    "estop_events": <int>,
    "notes": "<conditions during eval>"
  },

  "artifacts": {
    "training_log": "outputs/training_log.csv",
    "eval_log": "outputs/eval_log.csv",
    "checkpoint": "outputs/checkpoint.pt",
    "plots": ["outputs/plots/loss.png", "outputs/plots/success_by_split.png"],
    "config": "config.yaml",
    "schema": "references/verification.schema.json"
  },

  "hardware_validation": {
    "performed": <bool>,
    "platform": "<e.g., LeRobot SO-101 bimanual>",
    "n_rollouts": <int | null>,
    "scoring_classifier": "<same as sim | different (specify) | null>",
    "sim_real_gap_pct_points": <float | null>,
    "conditions": "<lighting, operator, scene notes>",
    "notes": "<calibration, anomalies>"
  }
}
```

Every field marked as required by the spec's hypotheses must be filled. If a value cannot be computed (e.g., no hardware was used), use `null` and note in `notes`, not a fabricated number. **A separate JSON Schema file (`references/verification.schema.json`) accompanies this contract; the scaffold must emit `verification.json` such that it validates against the schema.**

## Workflow

### Step 1: Read the spec

Read `problem-spec.md` from the working directory. If it does not exist, ask the user before generating any code — do not hallucinate a spec. Extract:

- Task family and action/observation spaces (section 2)
- Robot platform(s) (section 3)
- Sensor stack and models, including calibration procedure (section 4)
- Environment / simulator (section 5)
- Data plan, including teleop rig and demo-audit plan (section 6)
- Policy and training plan, including deployment compute/latency budget (section 7)
- Evaluation protocol (section 8)
- Hypotheses (section 9)
- Hardware validation plan (section 10, if present)
- Safety envelope (section 11, mandatory if HW)
- Runtime / deployment evaluation (section 12)
- Success criteria (section 13)
- Ablation matrix (section 14)
- Failure modes to watch (section 15)
- Cross-bundle handoffs (section 18, if present)

If any required-for-hardware sections are missing while hardware is in scope, stop and ask the user — do not paper over.

### Step 2: Select the stack and confirm

Use the default mapping unless the spec overrides. Tell the user the choice and the alternatives in one line before writing code. Confirm Apple Silicon compatibility if the user is on a Mac (LeRobot, MuJoCo, robomimic, stable-baselines3 all work; Isaac Lab / ManiSkill require CUDA).

### Step 3: Scaffold the environment / task

Wrap, don't reimplement. For example:

- LeRobot tabletop IL → use `lerobot.common.envs` or define a `LeRobotDataset`-backed dataset; do not write a physics sim.
- ManiSkill3 → import the relevant task and customize sensors/reward via the standard hooks.
- MuJoCo MJX locomotion → use a Menagerie model where possible, write a thin `Task` wrapper.
- Habitat → import the standard navigation task and customize the reward / sensors.
- Crazyswarm2 → start from the official examples; add the controller in `policy/algo.py`.

If the spec calls for a custom sensor model (e.g., realistic LiDAR with motion-distortion, or a tactile noise model), put it in `env/sensors.py` with a docstring referencing the spec section and the datasheet/citation it's based on.

### Step 4: Scaffold the policy and algorithm

Use the framework's reference implementation as the starting point. Examples:

- ACT / diffusion policy → LeRobot's `lerobot.common.policies.act` and `lerobot.common.policies.diffusion`. Configure from the spec. Do not reimplement the network.
- PPO / SAC → stable-baselines3 or RSL-RL. Configure n_envs, hidden sizes, LR, and DR from the spec.
- VLA finetune → OpenVLA training script with LoRA configured per spec.
- MAPPO / QMIX → MARLlib or EPyMARL; specify the agent grouping and centralized-critic config in `config.yaml`.

If the spec calls for a method not in any open framework, scaffold it minimally and **flag this in section 17 of the spec for OSS contribution**.

### Step 5: Build the data pipeline

- For IL with an existing dataset (LeRobot Hub, Open-X, DROID, Bridge): load directly, no preprocessing assumptions beyond what's in the spec.
- For IL with new data: write a teleop-record script if it doesn't exist; otherwise import the framework's recorder.
- For RL: just `n_envs` configuration; no dataset per se.
- For multi-task: ensure language / goal conditioning is correctly threaded.
- **Always implement the OOD splits as named in the spec.** Do not silently merge them into one eval set.

### Step 6: Build the verification harness

`verify.py` must, in order:

1. Load the trained checkpoint
2. Capture provenance (git sha + dirty flag, config hash, dataset hash, env versions, seed manifest, timestamps)
3. For each split named in the spec's evaluation protocol, run the specified number of rollouts × seeds
4. Compute the per-split success rate, mean return, and 95% CI — use the Wilson interval for proportions or stratified bootstrap if seeds are unequal; document in `notes`
5. Populate `ablation_cells` from the spec's section 14, linking each cell to the hypotheses and split-results it covers
6. For each hypothesis, look up the relevant metric and compute the verdict — `inconclusive` when the CI crosses the threshold; set `ci95_crosses_threshold` explicitly
7. Detect known failure modes from the spec section 15 — write small detectors per failure mode (e.g., "compounding-error proxy = success rate drop between first-half and second-half of episode"; "language-conditioning collapse = success with random goal tokens within 5pp of success with correct tokens"; "swarm role collapse = entropy of per-agent action distribution under fixed observation")
8. Emit `outputs/verification.json` with the exact schema; validate against `references/verification.schema.json` (use `jsonschema` Python package); fail loudly if validation fails
9. Emit optional plots into `outputs/plots/`

The harness must be deterministic given a seed: same checkpoint + same eval seeds = same verification.json (modulo floating-point).

### Step 7: Build the safety harness (mandatory if real hardware is in scope)

Write `env/safety.py` separately from `env/task.py`. The safety module:

- Enforces workspace bounds, joint pos/vel/torque caps, F/T caps as **hard guards on the commanded action**, not as soft suggestions to the policy
- Logs every breach to `outputs/safety_log.csv` (timestamp, type, magnitude, action requested, action issued, recovery taken)
- Implements an e-stop interface (hardware button GPIO and/or keyboard interrupt and/or watchdog timeout)
- Implements a pre-run checklist function that gates start-up (calibration check, comm test, dry-run option)
- Is callable independently of `eval_real.py` so dry-running and unit testing are possible

Safety is not optional. If the spec section 11 is "N/A — sim only", omit `safety.py`; otherwise it must exist.

### Step 8: Build the latency / runtime harness (if spec section 12 is non-trivial)

Write `measure_latency.py` separately. It must:

- Load the checkpoint on the deployment-target hardware (or note when run on dev hardware as a proxy)
- Run a fixed number of inferences with representative observations and record p50/p95/p99 latency, memory peak, and power draw if measurable
- Validate against the spec's section 12 budget; report breach or pass
- Update the `runtime` field of `verification.json` and write the per-inference series to `outputs/latency_log.csv`

For Jetson targets specifically, document `jetson-stats` (`jtop`) as the recommended source for memory and power numbers.

### Step 9: Build the hardware validation harness (if applicable)

If the spec has a hardware validation plan, write `eval_real.py` separately. It must:

- Run the same evaluation protocol as `verify.py` on the real robot, **using the same success classifier** (or document the divergence explicitly in `hardware_validation.scoring_classifier`)
- Use `env/safety.py` as its first import; refuse to run without it
- Log to a separate `outputs/eval_real_log.csv`
- Update the `hardware_validation` field of `verification.json` (or write a sibling `verification_real.json` with the same schema and `hardware_validation.performed: true`)

Be conservative: never write a hardware controller that defaults to high gains; the spec's robot config decides those.

### Step 10: Write `run.py` and `config.yaml`

`run.py` is the single entrypoint. It reads `config.yaml`, calls train, then calls verify, then optionally `measure_latency.py`. It should be runnable as `python run.py` from the project root.

`config.yaml` mirrors the spec's sections 2–14 in machine-readable form. Every choice in the spec should appear in `config.yaml` with the same naming. The schema reference path is fixed at `references/verification.schema.json`.

### Step 11: Write a README

A short `README.md` in `robotics_run/` with:

- One-paragraph problem summary
- Prerequisites (Python version, OS, CUDA-or-MPS, framework install commands)
- "How to run" — three commands max
- "How to verify the run" — one command, points at `verification.json` and the schema
- Cost note if hardware is involved
- Safety section if HW: where the e-stop is, how to reset

### Step 12: Sanity-run before declaring done

Run a minimal smoke test:

- For sim: 1–2 minutes of training, run verification on one small split, validate the resulting `verification.json` against the schema
- For IL: load the dataset, run the demo-quality audit, run a single training step, confirm no shape errors
- For hardware: dry-run safety harness, no real motion — confirm communication, e-stop, and pre-flight pass

Report the smoke-test result and any flags before saying the scaffold is complete.

## A worked example

For the bimanual cloth-folding spec from the problem-spec example:

- Stack: LeRobot (PyTorch) on MPS.
- `env/task.py`: thin wrapper around LeRobot's bimanual SO-101 robot interface; reward not used (IL); success classifier is a vision-based "is cloth folded" check.
- `env/sensors.py`: 2× wrist cams (built-in) + 1× RealSense D435i overhead; sync at 30 Hz.
- `policy/model.py`: thin config-driven choice between LeRobot ACT and LeRobot diffusion policy.
- `data/dataset.py`: LeRobotDataset over the recorded folds; splits = {in_distribution, ood_new_texture, ood_new_lighting}.
- `train.py`: LeRobot training loop with WandB-or-CSV logging.
- `verify.py`: 30-rollout eval per split × 3 seeds, compute success and CI, evaluate H1 (diffusion ≥40% on OOD, beats ACT by ≥15pp).
- `eval_real.py`: real robot rollouts on physical setup — same protocol, separate logging.
- `config.yaml`: all hyperparameters.

## Anti-patterns

- **Reimplementing what already exists.** If LeRobot has ACT, use it. If MARLlib has MAPPO, use it.
- **Skipping the verification harness.** Without `verification.json`, the analysis skill can't run.
- **Silently merging eval splits.** The OOD splits in the spec are load-bearing.
- **Hardcoding hyperparameters.** They live in `config.yaml`, mirroring the spec.
- **Pretending sim and real are equivalent.** Always emit them as separate evaluations.
- **Building hardware code without safety guards.** Force limits and workspace bounds are not optional.
- **Failing to flag CUDA-only stacks for an MPS user.** Surface this before the user spends an hour debugging.
- **Faking numbers in verification.json.** Every value must come from the harness; missing values are `null` with an explanation.

## Handoff

When the scaffold is written and the smoke test passes, tell the user:

> Scaffold is at `robotics_run/`. Smoke test passed [or: failed with X — please address before training]. Train with `python run.py` and verify with `python verify.py`. When you have `outputs/verification.json`, the `robotics-analysis-report` skill will produce the adversarial review.
