# Robotics Problem Spec: Decentralized Crazyflie Swarm Coverage

## 1. Problem statement
We are studying decentralized coverage of a netted indoor volume by a small Crazyflie swarm under realistic communication models. The study compares a learned MAPPO controller against a stigmergic-pheromone baseline, in an Indian-context lab with a hardware budget under ₹150 000. The headline question is whether MAPPO with bandwidth-limited communication holds up in hardware when the sim radio model differs from the real one.

## 2. Task definition
- Task family: aerial multi-agent coverage
- Action space per agent: 3-D velocity setpoint (vx, vy, vz) at 50 Hz; yaw held fixed
- Observation space per agent: own position and velocity from Lighthouse + onboard IMU, multi-ranger 4-direction proximity, 16-float comm message at 10 Hz from each neighbor
- Episode length: 120 s
- Reward / success criterion: ≥ 85% volumetric coverage of an 8 m × 5 m × 2.5 m arena, no inter-agent collisions

## 3. Robot platform(s)
- Primary: Crazyflie 2.1 quadrotors with flow deck v2, multi-ranger deck, Lighthouse deck; ~$200/drone (~₹18 000)
- Localization: 2 × Lighthouse v2 base stations (~₹30 000 total)
- Cost-efficient alternative: HTC Vive Trackers as a fallback if Lighthouse availability is poor; same lab volume
- Number of robots: variable N ∈ {3, 5, 8}; spec runs include N=5 as primary

## 4. Sensor stack and sensor models
- Onboard IMU: factory-calibrated; bias-drift over an episode assumed negligible at 120 s
- Flow deck: optical flow at 100 Hz for low-altitude stabilization
- Multi-ranger deck: 4 × ToF rangefinders at 10 Hz; range 2 m; noise modeled in sim as additive Gaussian with σ ≈ 5 mm + multiplicative 2% (Crazyswarm2 defaults adjusted to indoor)
- Lighthouse localization: position with σ ≈ 5 mm; loss-of-sight handling — emit RTL trigger
- Synchronization: software-stamped at 10 Hz comm rate; worst-case skew ≤ 50 ms
- Calibration: Lighthouse extrinsic established with the geometry-estimation procedure before each session; tolerance ≤ 10 mm RMS over the arena

## 5. Environment and simulator
- Simulator: Crazyswarm2-sim under ROS2 Humble for training and large-scale ablations
- Scene: rectangular arena, 8 × 5 × 2.5 m, ceiling and walls modeled as boundary conditions, no obstacles in v0
- Physics fidelity: rigid-body with linear drag; sufficient for low-speed coverage
- Domain randomization: motor delay U(5, 30) ms, mass ±5%, IMU bias drift U(0, 0.01) rad/s, comm packet loss U(0, 25%)
- Sim-to-real strategy: DR + indoor radio-loss model swept across {ideal, 5% loss, 20% loss}
- Real-world environment: netted indoor lab arena, Lighthouse-instrumented

## 6. Data
- Source: RL — no demonstrations
- Existing dataset: N/A
- For RL: ≥ 4096 parallel sim envs in Crazyswarm2-sim; 200 M env-steps total per policy

## 7. Policy and training plan
- Policy class: MAPPO with centralized critic, decentralized execution; stigmergic-pheromone controller as a non-learned reference baseline
- Architecture: per-agent MLP, 3 × 128 hidden units, tanh; comm message is a 16-float vector emitted at 10 Hz
- Training stack: MARLlib + stable-baselines3 PPO backbone wrapped for MAPPO
- Training compute: single CUDA GPU (RTX 4090 or equivalent); ≈ 8 GPU-hours per policy
- Deployment compute: per-drone inference performed on a Crazyflie radio gateway PC at < 20 ms per cycle, 10 Hz outer comms loop, 100 Hz position-control inner loop
- Uncertainty / anomaly detection at runtime: comm-timeout watchdog triggers RTL on any agent that hasn't heard from ≥ 1 neighbor in 1 s

## 8. Evaluation protocol and benchmarks
- Benchmark: custom (no public benchmark for indoor coverage on Crazyflies at this scale)
- Metrics: coverage fraction at t=120 s, time-to-85%-coverage, inter-agent collision count, communication-bandwidth usage
- Eval splits: in_distribution (N=5, ideal comms), ood_N3, ood_N8, ood_comm_5pct, ood_comm_20pct
- 50 sim rollouts × 3 seeds per (policy, split); hardware: 20 rollouts per split on a decisive subset
- Statistical reporting: Wilson 95% CI for proportions, stratified bootstrap for coverage means

## 9. Hypotheses (falsifiable)
- **H1**: MAPPO with 16-float / 10 Hz comms achieves ≥ 85% coverage in ≤ 120 s on N=5 in sim and ≥ 70% coverage in hardware; the pheromone baseline reaches ≥ 60% in sim (acts as the floor).
- **H2**: MAPPO scales — coverage at N=8 in sim is within 10 pp of N=5; coverage at N=3 is at least 5 pp lower than N=5 (capacity-limited).
- **H3**: Sim-to-real degradation under realistic radio (20% packet loss) is at most 25 pp below sim with the same loss model, indicating the radio model is the dominant gap, not the dynamics.

## 10. Hardware validation plan (cost-efficient)
- Decisive hardware hypotheses: H1 and H3 are tested on hardware; H2's N=3 and N=8 are sim-only in v0
- BOM: 8 × Crazyflie 2.1 with decks (~₹100 000 for the lot incl. spares) + 2 × Lighthouse v2 (~₹30 000) + radio-gateway PC and Crazyradio PA dongles (~₹15 000) + netting and rig (~₹15 000) ≈ ₹150 000 + a small buffer
- Cheap-first ordering: validate single-drone Lighthouse loop, then 3-drone formation, then full N=5 coverage before any N=8 hardware run
- Indian-context note: Crazyflie hardware is reliably importable; Lighthouse base stations are intermittent — Vive Tracker is the documented fallback

## 11. Safety envelope (mandatory)
- Workspace: 8 × 5 × 2.5 m netted volume; altitude cap 2.2 m enforced by per-drone software clamp
- Per-drone velocity cap 1.5 m/s in the horizontal plane, 0.8 m/s vertical
- E-stop: laptop space-bar triggers Crazyswarm2 emergency-land on all drones; physical kill-switch on the gateway PC cuts radio output
- RTL on radio loss > 1 s or battery < 3.4 V
- Human-presence handling: lab door interlock; no humans inside the netted volume during runs
- Pre-flight checklist: Lighthouse extrinsic check, battery voltage > 3.9 V per drone, radio test exchange of 100 packets per drone, manual yaw bias check
- Logging: every clamp, RTL, low-battery, and packet-loss event to `outputs/safety_log.csv`

## 12. Runtime / deployment evaluation
- Target: Crazyradio PA + Linux gateway PC; per-drone inference must complete in < 20 ms p95
- Control rate: 10 Hz comm / 100 Hz inner loop, jitter ≤ 5 ms p99
- Memory: < 1 GB on the gateway PC across all drones combined
- Power: not battery-constrained on the gateway PC; per-drone Crazyflie battery target ≥ 5 minutes flight time
- Anomaly detection: comm-timeout watchdog (above) is the only runtime detector in v0

## 13. Success criteria
- H1 confirmed: ≥ 85% sim coverage and ≥ 70% hardware coverage at N=5 with the specified comm config; pheromone ≥ 60% sim
- H2 confirmed: |coverage(N=8) − coverage(N=5)| ≤ 10 pp; coverage(N=3) ≤ coverage(N=5) − 5 pp
- H3 confirmed: |sim_realistic_radio − hardware| ≤ 25 pp

## 14. Ablation matrix
| Factor | Levels |
|---|---|
| N agents | 3, 5, 8 |
| Comm bandwidth (floats) | 0, 8, 16 |
| Comm realism (packet loss) | ideal, 5%, 20% |

Run cells: a 9-cell subset of the 27-cell cross-product. Specifically: {(N=5, 16, ideal), (N=5, 16, 5%), (N=5, 16, 20%), (N=5, 8, ideal), (N=5, 0, ideal), (N=3, 16, ideal), (N=8, 16, ideal), (N=5, 16, 20%) on hardware, (N=5, 0, ideal) on hardware as the no-comm baseline}.

## 15. Known failure modes to watch for
- Deadlock at narrow regions of the arena (corners)
- Role collapse — all agents converge to homogeneous behavior with no specialization
- Sim-to-real degradation when the indoor-radio loss distribution differs from the training distribution
- Over-fit to the specific arena geometry — flagged but not tested in v0
- Battery skew across the fleet causing asymmetric range degradation late in episodes
- Lighthouse occlusion when multiple drones bunch up

## 16. Combinatorial / compositional extensions (deferred but named)
- Outdoor flight with GPS-based localization (separate spec; substantial safety re-write)
- Heterogeneous swarm — mix in a single quadruped (Unitree Go2) as a ground agent
- Add a stigmergic communication channel layered on top of MAPPO

## 17. Open-source capability gaps to build (if any)
- A public dataset of indoor Crazyflie radio-loss distributions for Indian labs (electromagnetic environment differs from Western reference labs) — this study can collect and ship it.
- A clean Crazyswarm2 ↔ MARLlib bridge; current bridges are bespoke per lab.

## 18. Cross-bundle handoffs (if any)
- DhyutimaanForensics — if the swarm later perceives via cameras, run a synthetic-frame detection sweep on any internet-augmented training data.
- DhyutimaanPI — the radio-channel model is a natural place for a learned residual: pure-physics propagation + PINN-style residual on measured indoor data.

## 19. Out of scope
- Outdoor flight, GPS, weather effects
- Heterogeneous swarms
- Aerial manipulation
- Long-duration missions ( > 5 min per drone)
- Adversarial multi-agent scenarios
