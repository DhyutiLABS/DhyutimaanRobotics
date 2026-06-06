# Quickstart

A one-page walkthrough of the DhyutimaanRobotics pipeline.

## Step 1 — Frame the question (uses `literature-survey-robotics`)

Ask the question. Add **"Indian context"** if relevant.

> *"I want to compare diffusion policy vs ACT for bimanual cloth folding on cheap arms. Indian context — keep it under ₹150k total spend."*

Claude runs `literature-survey-robotics` and produces `robotics-knowledge-base.md` covering:

- Taxonomy of relevant methods
- Dataset & benchmark landscape with eval-protocol caveats
- Hardware deep dive (LeRobot SO-100/SO-101, Crazyflie, etc.) with USD/INR pricing
- Simulator and sensor-model landscape
- Multi-agent / swarm / multi-task sections (when relevant)
- Open problems and contested points
- Falsifiable hypotheses worth pursuing
- Combinatorial / compositional opportunities
- Open-source capability gaps
- Indian context section (sources, hardware, funding, deployment) — only if triggered

## Step 2 — Specify the problem (uses `robotics-problem-spec`)

> *"Use that survey to write a problem spec for the diffusion-vs-ACT bimanual cloth folding study."*

Claude runs `robotics-problem-spec` and produces `problem-spec.md`:

- Task definition (action/observation spaces, rates)
- Robot platform(s) and sensor stack with cost
- Environment / simulator (or hardware-first decision)
- Data plan (existing dataset or new collection plan)
- Policy and training plan
- **Falsifiable hypotheses** (intervention + metric + threshold + eval split)
- Evaluation protocol with **mandatory OOD splits**
- Cost-efficient hardware validation plan
- Failure modes to watch
- Compositional extensions deferred
- Open-source capability gaps to build
- Out of scope

The spec is the contract. Don't proceed until it's right.

## Step 3 — Scaffold the implementation (uses `robotics-scaffold`)

> *"Scaffold this."*

Claude runs `robotics-scaffold` and produces `robotics_run/`:

```
robotics_run/
├── env/{task,sensors,reward}.py
├── policy/{model,algo}.py
├── data/dataset.py
├── train.py
├── verify.py                  # produces verification.json
├── eval_real.py               # only if hardware in spec
├── run.py
├── config.yaml
└── outputs/                   # created at runtime
    ├── training_log.csv
    ├── eval_log.csv
    ├── checkpoint.pt
    └── verification.json      # ← the inter-agent contract
```

Stacks wrapped (never reimplemented): LeRobot, Isaac Lab, MuJoCo MJX, ManiSkill3, RoboSuite, robomimic, Habitat, MARLlib, Crazyswarm2, OpenVLA.

Train: `python run.py`
Verify: `python verify.py`

## Step 4 — Analyze adversarially (uses `robotics-analysis-report`)

> *"Did it work?"*

Claude runs `robotics-analysis-report` and produces `analysis-report.md`:

- Headline verdict (with the **OOD number**, not just in-distribution)
- Hypothesis verdicts (confirmed / refuted / **inconclusive** when CI crosses threshold)
- Training-curve adversarial read (mode collapse, reward hacking, overfitting)
- Per-split breakdown with seed dispersion
- **OOD-split stress test**: does the split actually shift the distribution?
- Sim-to-real gap analysis (when applicable)
- Multi-agent / swarm / multi-task checks (when applicable)
- Comparison to baselines (with protocol-parity check)
- Statistical reporting honesty check
- **"What this run does NOT tell us"** (mandatory section)
- Recommended next steps with target hypotheses
- Open questions for the user

## Loop

The "Recommended next steps" section of the analysis is the natural feeder into a fresh `robotics-problem-spec` for the next iteration. Repeat.
