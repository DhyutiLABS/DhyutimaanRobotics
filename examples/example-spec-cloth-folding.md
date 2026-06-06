# Robotics Problem Spec: Bimanual Cloth Folding on LeRobot SO-100s

## 1. Problem statement
We are teaching a bimanual setup of two LeRobot SO-101 arms to fold a single 50 cm × 50 cm hand towel by picking it from flat, folding once along the long axis, and stacking. The study compares ACT against diffusion policy under identical demonstration data, in an Indian-context lab with a total hardware budget under ₹150 000. The headline question is whether diffusion policy generalizes better than ACT to held-out cloth textures and lighting conditions.

## 2. Task definition
- Task family: tabletop bimanual deformable manipulation
- Action space: 12-D joint-position deltas (6 per arm) at 30 Hz; gripper commands as a separate binary channel per arm
- Observation space: 2 × wrist RGB cameras (built-in SO-101 wrist cams, 640×480 @ 30 Hz), 1 × overhead RealSense D435i RGB-D (640×480 @ 30 Hz), 12-D joint positions at 50 Hz, 2-D gripper state
- Episode length: 30 s maximum; terminate on success classifier or timeout
- Reward / success criterion: binary success — cloth ends folded along the long axis with no corner more than 5 cm displaced; vision-based classifier validated against operator labels

## 3. Robot platform(s)
- Primary: 2 × LeRobot SO-101 arms; 6 DOF each; ~400 g payload; ~$400/arm (~₹35 000) — importable to India via LeRobot's standard supply chain
- Static workstation: dual-arm mount + RealSense D435i (~$300, ~₹30 000) overhead
- Cost-efficient alternative: not needed — SO-101 is already the budget option in this class
- Number of robots: 2 (bimanual single station)

## 4. Sensor stack and sensor models
- Wrist cams (× 2): SO-101 built-in, USB; factory intrinsics; no re-calibration in v0
- Overhead RealSense D435i: RGB-D at 30 Hz; factory intrinsics; **extrinsic to robot base must be re-calibrated** via AprilTag rig before each multi-day session; tolerance: < 5 mm translation, < 0.5° rotation
- No noise / artifact model needed in v0 — this is hardware-first
- Failure modes not captured: rolling-shutter motion blur on fast cloth motion, glare on shiny cloth, occlusion of the cloth by the arms themselves
- Synchronization: software stamping; worst-case skew ≤ 33 ms assumed

## 5. Environment and simulator
- Simulator: **none in v0**. Cloth simulation is its own can of worms and would dominate the study; go data-driven from the start. Note explicit out-of-scope for sim.
- Real-world environment: lab tabletop, controlled lighting

## 6. Data
- Source: teleoperation
- Existing dataset: none — this study produces a new LeRobot-Hub-publishable dataset
- Teleoperation rig: SO-101 leader-follower pairs (one leader per arm; 2 operators)
- Collection plan: 100 demonstrations across 4 cloth textures × 3 lighting conditions; ≥ 2 operators with round-robin; ≈ 3 hours of operator time
- Demonstration quality audit: pre-training audit confirming operator success rate ≥ 90% on the recordings, action-trajectory smoothness within a normal range, inter-operator divergence on identical scenes ≤ 20% trajectory MSE
- Preprocessing: standard LeRobot normalization, action chunking applied at policy level
- Train / val / OOD-eval splits:
  - in-distribution: 3 of 4 textures × 2 of 3 lighting conditions
  - ood_new_texture: held-out 4th texture, training lighting only
  - ood_new_lighting: training textures, held-out 3rd lighting condition

## 7. Policy and training plan
- Policy class: LeRobot ACT and LeRobot diffusion policy, identical observation/action specs
- Architecture: framework defaults; ACT with chunk h=8, diffusion policy with chunk h=16
- Training stack: LeRobot on PyTorch
- Training compute: Apple Silicon M5 Pro MPS or single CUDA GPU
- Wall-clock budget: ≤ 6 hours per policy on MPS; ~3 GPU-hours total across both
- Deployment compute: not applicable — eval runs on the same workstation as training
- Uncertainty / anomaly detection at runtime: none in v0; flag as a v0.2 extension

## 8. Evaluation protocol and benchmarks
- Benchmark: custom — no existing benchmark for bimanual cloth folding on SO-101 at this scale
- Metrics: success rate (primary), trajectory completion time, gripper-state stability
- Eval splits: in-distribution, ood_new_texture, ood_new_lighting
- 30 rollouts per split × 3 seeds per policy
- Statistical reporting: Wilson 95% CI for success-rate proportions, per-seed dispersion reported

## 9. Hypotheses (falsifiable)
- **H1**: On the ood_new_texture + ood_new_lighting joint OOD set, diffusion policy (h=16) achieves ≥ 40% success and beats ACT (h=8) by ≥ 15 percentage points (30 rollouts × 3 seeds; Wilson 95% CI of the gap excludes zero).
- **H2**: On the in-distribution split, both policies achieve ≥ 75% success; failure to reach this threshold indicates the demonstration corpus is the bottleneck, not the policy class.
- **H3**: ACT with chunk h=8 produces visibly jerkier actions (mean spectral content above 5 Hz at least 2× that of diffusion policy h=16) on identical eval rollouts.

## 10. Hardware validation plan (cost-efficient)
- This **is** the hardware study; sim is out of scope.
- BOM: 2 × SO-101 (~₹70 000) + RealSense D435i (~₹30 000) + dual-arm mount + AprilTag rig (~₹10 000) + spare grippers and cables (~₹10 000) ≈ ₹120 000 total
- All decisive hypotheses (H1, H2, H3) are tested on hardware
- Cheap-first ordering: build the rig and confirm a single-arm pick-and-place demo before doubling spend on the second arm; then collect data; then train; then eval

## 11. Safety envelope (mandatory)
- Workspace: 60 cm × 60 cm × 40 cm box centered above the table; software clamp on the commanded end-effector pose
- Joint position limits per SO-101 datasheet; joint velocity capped at 60% of datasheet max; effective torque capped at 70%
- E-stop: keyboard interrupt on the workstation + a separate panic key cutting power to both arms via a USB relay; recovery requires manual re-homing
- Human-presence handling: operator stays seated outside the workspace footprint during rollouts; visual confirmation before each pre-run check
- Pre-run checklist: AprilTag extrinsic check, joint home position confirmed, e-stop test, RealSense stream live
- Logging: every workspace-clamp or velocity-cap event written to `outputs/safety_log.csv`

## 12. Runtime / deployment evaluation
- Not applicable — this is an algorithmic study on the same workstation that trains. Latency, control-rate jitter, memory, and power are unmeasured and unclaimed.

## 13. Success criteria
- H1 confirmed: diffusion policy ≥ 40% on joint OOD set, beating ACT by ≥ 15 pp with the CI of the gap excluding zero
- H2 confirmed: both policies ≥ 75% in-distribution
- H3 confirmed: action-spectral ratio ≥ 2× as defined

## 14. Ablation matrix
| Factor | Levels |
|---|---|
| Policy | ACT, diffusion policy |
| Action chunk | 8 (ACT default), 16 (diffusion default) |
| Wrist cam | on, off |

Run cells: {ACT, 8, on}, {diffusion, 16, on}, {diffusion, 16, off}. The wrist-off cell tests whether wrist cameras are doing real work or are redundant given the overhead RealSense.

## 15. Known failure modes to watch for
- Cloth-in-the-air singularities causing vision-classifier confusion
- Wrist-cam pinhole issues with shiny cloth textures
- Action-chunk-too-short for the unfold-and-flatten subphase (specifically a concern for ACT h=8)
- Demonstration inconsistency between the two operators on the same scene
- Operator inadvertently cueing the policy by being visible in the overhead frame during OOD-lighting eval — eval protocol mandates operator out of frame

## 16. Combinatorial / compositional extensions (deferred but named)
- Add tactile (AnySkin on the gripper fingertips) to test whether contact sensing reduces failures on cloth-slip
- Extend to a fold-then-stack sequence of length 3
- Add a language-conditioning channel for "fold along long axis" vs "fold along short axis"
- Cross-platform replication on Koch arms to test whether the policy class transfers across arms

## 17. Open-source capability gaps to build (if any)
- There is no clean LeRobot-native bimanual cloth-folding dataset at this scale; the produced dataset should be published to the LeRobot Hub.
- A reusable cloth-fold success classifier that takes the overhead-RGB stream is independently useful; ship as a small standalone repo.

## 18. Cross-bundle handoffs (if any)
- DhyutimaanCV — for a follow-up real-to-sim study via 3D Gaussian Splatting of the lab scene; would enable a sim-augmented variant to test data efficiency.
- DhyutimaanForensics — if the dataset is later augmented with internet-video pretraining, run a synthetic-frame detection sweep before mixing.

## 19. Out of scope
- Multi-cloth handling (one towel at a time)
- Fold sequences longer than 2
- Garments with sleeves
- Cross-room or outdoor lighting
- Sim and sim-to-real
- Real-time deployment outside this lab
