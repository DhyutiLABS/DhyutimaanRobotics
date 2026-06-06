---
name: literature-survey-robotics
description: Conduct a focused literature survey on robotics and AI-in-robotics and produce a structured knowledge base the robotics-problem-spec skill can consume. Use whenever the user asks for a lit review, state of the art, or recent work on robot learning, imitation learning, diffusion policy, ACT, VLA models, sim-to-real, sensor modelling (LiDAR, depth, IMU, tactile, event), simulators (Isaac Sim/Lab, MuJoCo, Gazebo, Genesis, Habitat, ManiSkill, RoboSuite), swarm and hive-mind coordination, multi-agent RL, multi-task and lifelong robot learning, programmable robots (ROS2, MoveIt, Open-X), or RL for manipulation and locomotion. Also trigger when the user uploads robotics papers for synthesis, names a benchmark (LIBERO, ManiSkill, CALVIN, RLBench, Meta-World, BEHAVIOR), or says 'Indian context' as a trigger word for India-specific scoping (frugal hardware, monsoon/dusty outdoor, IISc/IIT/IIIT/CAIR labs, ANRF/DST funding, agri/healthcare deployment). Output is robotics-knowledge-base.md.
---

# Robotics Literature Survey

This skill conducts a focused, structured literature survey on robotics and AI-in-robotics topics and emits a knowledge base in the format the `robotics-problem-spec` skill directly consumes. The output is *operational*, not encyclopedic — the question this survey answers is always "what does this tell us to try next, on what hardware, with what data, evaluated how?", not "everything ever written on robot learning".

This skill is a specialization of the general `literature-survey` skill (if present). The robotics specialization adds:

1. A robotics-specific taxonomy spanning policy learning, simulation, sensing, and multi-agent coordination
2. Mandatory coverage of dataset and task benchmarks, with eval-protocol caveats
3. A hardware deep-dive section (compute, sensors, actuators, cost envelopes)
4. A combinatorial / compositional "what to chain" section that surfaces cross-cutting opportunities
5. An optional **Indian context** lens triggered by the user

## When to use this skill

Trigger when the user:

- Asks for a literature survey, review, SOTA snapshot, or "recent work" on any robotics subtopic
- Names a specific task (manipulation, locomotion, grasping, navigation, swarm formation), benchmark (LIBERO, ManiSkill, CALVIN, RLBench, Meta-World, BEHAVIOR, Habitat, NetHack/Procgen for embodied agents), or platform (Franka, UR5, Spot, Go2, Unitree H1, AlohaTM, LeRobot SO-100, OpenManipulator, Crazyflie, TurtleBot)
- Uploads robotics papers and asks for synthesis
- Asks about a failure mode ("why does sim-to-real fail for contact-rich tasks?") and wants references
- Is preparing a problem spec and needs grounding in prior work
- Mentions "hive mind", "swarm", "multi-agent", "decentralized", "compositional", "hierarchical", "world model", "VLA", "diffusion policy", "imitation", "behavior cloning", "RLHF for robots", "sim-to-real", "real-to-sim"
- Says **"Indian context"** as a trigger word — in which case the search and framing must be navigated accordingly (see the dedicated section below)

Do *not* trigger this skill for implementation questions, analysis of completed runs, or pure ML literature with no embodied/robotic relevance.

## Sources to search

Search in this rough order of priority:

1. **arXiv** (cs.RO, cs.LG, cs.AI, cs.CV) — most robotics ML work is here first
2. **Conference proceedings** — CoRL, RSS, ICRA, IROS, NeurIPS, ICLR, ICML, CVPR (for perception)
3. **Robot learning hubs** — Hugging Face LeRobot, Open-X Embodiment, Physical Intelligence (π0), DeepMind robotics, Toyota Research Institute, Stanford IRIS, Berkeley AI/RAIL, ETH RSL, MIT CSAIL
4. **Benchmarks and datasets** — official sites and leaderboards (LIBERO, ManiSkill, CALVIN, RLBench, Meta-World, BEHAVIOR, Habitat, RoboCasa, DROID, Bridge, RT-X)
5. **Simulator docs** — Isaac Sim / Isaac Lab, MuJoCo (Menagerie), Genesis, Gazebo / Ignition, PyBullet, Habitat, NVIDIA Cosmos, ProcTHOR
6. **GitHub** — high-star implementations; these often reveal which methods actually work
7. **Journal of Field Robotics**, **T-RO**, **IJRR**, **Science Robotics** — for systems and field studies
8. **For Indian context (only when triggered)** — IISc RBCCPS, IIIT Hyderabad RRC, IIT Bombay/Madras/Delhi/Kanpur robotics groups, CAIR/DRDO, TIH-iHub @ IIIT-H, ARTPARK (IISc), ANRF / DST / MeitY funded projects, Sangam initiative, India-specific deployments (agriculture, healthcare, last-mile, ASHA-worker support)

If MCP connectors are available (Semantic Scholar, arXiv), prefer them over web search — they return structured metadata.

## Query expansion (this is where the survey earns its keep)

A good robotics survey query is almost never a single phrase. **Always** expand along multiple axes before searching. Generate 8–15 queries spanning:

- **Capability axis**: manipulation, locomotion, navigation, grasping, peg-in-hole, deformable manipulation, soft robotics, mobile manipulation, aerial manipulation, swarm coordination, humanoid whole-body
- **Method axis**: behavior cloning, diffusion policy, ACT/transformer policy, RL (PPO, SAC, DreamerV3, TD-MPC2), world models, VLA models (RT-2, OpenVLA, π0, π0.5, Octo, RDT-1B, GR00T, Helix), hierarchical RL, MoE policies, residual policy learning, DAgger / HG-DAgger / interactive IL, RLHF and preference-based RL for robots
- **Data axis**: teleoperation, kinesthetic, play data, internet videos (UniPi, Vid2Robot), human video pretraining (HumanPlus, R3M, VC-1, Theia), Open-X, DROID, Bridge, RoboCasa, BEHAVIOR-1K, DexMimicGen, egocentric datasets (Ego4D, EpicKitchens), Mobile ALOHA datasets
- **Simulator axis**: Isaac Sim/Lab, MuJoCo MJX, Genesis, Gazebo, Habitat, PyBullet, ManiSkill, RoboSuite, RoboCasa, NVIDIA Cosmos / world models, differentiable simulators (Brax, Warp, dflex, Genesis), Newton physics, **real-to-sim** pipelines (URDF-from-video, NeRF/3DGS-to-sim, Real2Sim2Real, RoboGen)
- **Sensor axis**: RGB, depth (RealSense, Zed, ToF), LiDAR (Velodyne, Ouster, Livox, solid-state), IMU, force/torque, tactile (DIGIT, GelSight, ReSkin, AnySkin), event cameras (DAVIS, Prophesee), audio, thermal, mmWave, perception frontends (DUSt3R/MASt3R/VGGT/MoGe used as policy inputs)
- **Sim-to-real / real-to-sim axis**: domain randomization, domain adaptation, system identification, real-to-sim (Real2Sim2Real, URDF-from-video, 3DGS scene reconstruction), differentiable simulation for system ID, residual sim-to-real, action-chunking smoothing, teacher-student privileged distillation
- **Multi-agent / swarm / hive-mind axis**: MAPPO, QMIX, MADDPG, decentralized partially observable MDP (Dec-POMDP), pheromone/stigmergic algorithms, flocking (Reynolds, Vicsek), formation control, consensus, distributed SLAM, collective intelligence, **communication realism** (bandwidth, latency, packet loss, range, line-of-sight), heterogeneous swarm
- **Compositional / multi-task axis**: skill chaining, options framework, hierarchical policies, language-conditioned policies, task planning with LLMs (SayCan, Code-as-Policies, VoxPoser, ReKep, MOKA, RoboFlamingo), foundation-model-as-planner, LLM-as-reward, scene-graph planning
- **Foundation models for robotics**: VLA generalist policies (above), foundation perception (SAM, SAM-2, Grounded-SAM, CLIP, DINOv2, DINOv3, Theia), foundation-model fine-tuning recipes, scaling-law claims and their replication status
- **Runtime / deployment axis**: latency, jitter, inference acceleration (TensorRT, ONNX, Hailo, Coral, quantization), edge deployment on Jetson family, anomaly detection, uncertainty estimation (ensembles, energy scores, classifier heads), abstention policies, graceful degradation
- **Safety / assurance axis**: workspace bounding, control-barrier functions, safe RL, runtime monitors, contract-based assurance for learned policies
- **Hardware axis**: Franka, UR5/UR10, xArm, Kinova, ALOHA, ALOHA 2, Mobile ALOHA, LeRobot SO-100/SO-101, Koch arms, OpenManipulator-X, ViperX, Unitree (Go1/Go2/G1/H1), Boston Dynamics (Spot), Crazyflie, TurtleBot, Jackal, low-cost printable hands, soft grippers, gello and other low-cost teleop rigs
- **Failure-mode axis**: covariate shift, compounding error in BC, exploration in sparse reward, reward hacking, sim-to-real gap on contact, calibration drift, sensor noise, language-conditioning collapse, role collapse in multi-agent, distribution shift outdoors, monsoon/dust/glare

The robotics literature uses **wildly** inconsistent terminology, so synonym variation matters enormously. For each axis, generate 2–3 search queries.

Do not stop at the first page of results — important robotics work is often 2–3 pages deep on Semantic Scholar or buried in a workshop track at CoRL.

## Output: robotics-knowledge-base.md

Always produce a single markdown file named `robotics-knowledge-base.md` with this structure:

```markdown
# Robotics Literature Survey: <topic>

## Scope
What we searched for, what's in/out of scope, when this survey was done, whether the Indian context lens was applied.

## Headline findings
3–6 bullets. The most decision-relevant takeaways. What works, what's contested, what's open.

## Taxonomy of relevant work
Group papers by category (policy learning, simulation, sensing, multi-agent, etc.). For each category, give a 1-paragraph description, key papers (year + venue), the problem it addresses, and known limitations.

## Findings by task / capability
If the user has a specific task (e.g., bimanual cloth folding), dedicate a section to it covering what's been tried, what worked, what didn't, reference benchmarks, and PDE-of-failure-modes specific to it.

## Dataset and benchmark landscape
A table or structured list with, for each benchmark: name, modality (sim/real/both), task count, scale, evaluation protocol, headline metrics in the literature, *and known caveats* (eval inflation, overfitting to a fixed test set, sim-only nature, etc.). Cover at minimum the benchmarks listed in the query-expansion section above that are relevant.

## Hardware deep dive
For each platform / sensor relevant to the user's question:
- What it is, who makes it, indicative cost (USD and INR where possible)
- What software stack it ships with
- Known integration pain points (calibration, drivers, ROS compatibility)
- Cost-efficient alternatives or DIY equivalents (LeRobot SO-100, OpenManipulator, printable hands, Crazyflie clones, etc.)
- Indian-market availability and import friction, *if Indian context was triggered*

## Simulation landscape
Comparison of relevant simulators along: physics fidelity, GPU acceleration, sensor modelling, asset ecosystem, license, community size, learning curve. Be honest about which simulator is right for which question — e.g., Isaac Sim is heavy but rich; MuJoCo MJX is fast and clean but assets are sparser; Genesis is new and promising but young; Gazebo is the ROS default but heavyweight.

## Sensor modelling landscape
For each sensor modality relevant to the query, summarize how it is typically modelled in simulation (analytic vs ray-traced vs learned), what the dominant noise/artifact models are, and whether real-to-sim toolchains exist.

## Multi-agent / swarm / hive-mind section (only if relevant)
Approaches: centralized training decentralized execution, fully decentralized, stigmergic/pheromone, consensus, formation, role-based. Benchmarks: SMACv2, MAgent, MPE, Hide-and-Seek, robosuite multi-agent, Crazyswarm. **Communication realism** as a separate axis: bandwidth, latency, packet loss, range, line-of-sight — most swarm wins evaporate under realistic radio models. Open questions: communication-constrained coordination, heterogeneous swarms, sim-to-real for swarms.

## Compositional / multi-task / chaining section (only if relevant)
Skill libraries, hierarchical policies, language-as-glue, LLM-as-planner. Note which of these have been validated on real hardware vs. only in sim. Also flag whether language conditioning was ablated — if not, the claimed conditioning effect is unverified.

## Foundation-model section (only if relevant)
VLA generalist policies (OpenVLA, RT-2, π0, π0.5, Octo, RDT-1B, GR00T) and foundation perception backbones used as policy frontends (DINOv2/v3, Theia, DUSt3R/MASt3R/VGGT, SAM/SAM-2). For each: training-data scale, claimed zero-shot capability, third-party replication status, license, and weight-availability. Flag the gap between "zero-shot to a new robot" claims and the underlying datasets actually covering that robot.

## Runtime / deployment landscape (only if relevant)
For each candidate policy class, indicative inference latency and memory on common edge hardware (Jetson Orin Nano / NX / AGX, Hailo-8, Coral, x86 with consumer GPU). Quantization and acceleration options (TensorRT, ONNX). Anomaly / OOD detection methods used at runtime. Where the literature is silent on runtime, **say so** — it's a deployment-time omission worth flagging.

## Common failure modes documented in the literature
For each, cite the paper(s) that documented it, and any proposed remedies.

## Open problems and contested points
Where the literature disagrees, where benchmarks are gameable, where evaluation protocols differ. This is the highest-value section — the user's research opportunity lives here.

## Falsifiable hypotheses worth pursuing
3–5 candidates, each phrased as: *intervention + metric + threshold*. These are the seeds the problem-spec skill will pick from.

## Combinatorial / compositional opportunities
Cross-product ideas: pairs of methods, sensors, datasets, or tasks that have not been combined and where the combination is plausibly fruitful. Be specific and back each with reasoning (why hasn't this been tried? what would it test?).

## Open-source capability gaps
Where the literature names a method/benchmark/dataset that has no good open-source implementation, list it explicitly. These are candidates for the user to build.

## Indian context (only if triggered)
- Active Indian robotics groups, with their focus areas
- Funding streams (ANRF, DST, MeitY, Sangam, TIH/iHub network, ARTPARK)
- Deployment domains where India has comparative advantage or distinct problem statements (agri-robotics, ASHA-worker support, low-cost surgical assistance, monsoon/dusty outdoor SLAM, last-mile delivery, traffic-aware autonomy)
- Hardware constraints (import friction on Franka/Spot, INR cost of common rigs, availability of Jetson Orin / Raspberry Pi 5 / Coral / Hailo, monsoon-grade enclosures, dust-grade sensors)
- Datasets and benchmarks of Indian provenance, if any (IDD for driving, etc.)

## Implementation landscape
- ROS2 / Nav2 / MoveIt2 maturity for each task class
- Reference policy stacks (LeRobot, robomimic, robosuite, Octo, OpenVLA training repos)
- High-star open-source implementations with activity flags

## Recommended starting points for problem-spec
3–5 specific suggestions, each phrased so the problem-spec skill can act on it. Example: *"For a low-cost bimanual cloth-folding study on LeRobot SO-100s, the strongest open-source baseline is ACT + diffusion policy on the LeRobot dataset; covariate-shift failure under sleeve-out-of-distribution conditions is well-documented and an ideal target."*

## Cross-bundle synergies (Dhyutimaan family)
Where the user's question touches sibling bundles, name the synergy explicitly:
- **DhyutimaanCV** — for real-to-sim via 3D Gaussian Splatting / NeRF scene reconstruction; for using DUSt3R/MASt3R/VGGT as perception frontends; for world-model evaluation
- **DhyutimaanForensics** — for data hygiene on demonstration corpora (synthetic/edited frames, C2PA provenance) when datasets are scraped or generated; for detecting AI-augmented teleop data
- **DhyutimaanPI** — for residual physics models, soft-body / contact dynamics with PINN-learned components, differentiable simulation of governing equations
This section is short (3–5 bullets) and only present when relevant.

## Sources
Numbered list with full citations and links/DOIs.
```

## Workflow

### Step 1: Establish scope

Read the user's request and conversation context. Identify:

- Is there a specific task, capability, or robot platform?
- Is there a specific failure mode or sub-question in focus (sim-to-real, swarm coordination, tactile-based manipulation, etc.)?
- Is the user looking for "state of the field" or a targeted question?
- Has the user said **"Indian context"** anywhere? If so, the survey must navigate accordingly: bias source list toward Indian groups, surface Indian funding/deployment realities, prefer cost-efficient hardware paths, and reflect this in scoping and recommendations.
- Are there papers, repos, or hardware datasheets already uploaded that should be included?

If scope is broad ("survey robotics") — narrow with the user before searching. A broad survey is rarely what they need and is impossible to make operational. Suggest 2–3 narrower framings and let them pick.

### Step 2: Expand queries and search

Generate 8–15 search queries across the axes listed above. Run them in parallel where possible. For each result, capture title, authors, year, venue, link; extract what method, what platform/sim, what dataset/benchmark, what claim, what evidence. Note whether code, data, and hardware are open.

Do not stop at the first page of results.

### Step 3: Read the most important papers carefully

After the broad scan, pick 6–12 papers for closer reading based on citation impact (discounted for recency), relevance, methodological novelty, code availability, and hardware relevance (papers with real-robot results are more useful as references than sim-only).

For each, extract: task, platform, simulator (if any), data scale and provenance, architecture, training recipe, evaluation protocol, headline result with caveats, stated limitations.

### Step 4: Build the taxonomy

Don't pretend every paper fits cleanly — robotics methods are often hybrid. Some belong in multiple categories; some are outliers. Be honest in the categorization, and flag papers that are over-cited or under-tested (this is endemic in robotics — sim-only papers with one demo on hardware get cited as "real-robot validated").

### Step 5: Surface contested points

The robotics ML literature has real disagreements — whether VLA models generalize, whether diffusion policies beat ACT, whether sim-to-real RL has been "solved" for locomotion, whether language conditioning helps or merely overfits, whether swarm intelligence is more than a slogan. Name these debates and cite papers on each side.

### Step 6: Hardware deep dive

For every platform mentioned in the user's scope (or reasonably implied), produce a hardware sub-section. Cost should be quoted in USD and (when Indian context is triggered) INR with note of import friction. Always offer at least one **cost-efficient alternative**: LeRobot SO-100/SO-101 in lieu of Franka/UR for manipulation; Crazyflie 2.1 + Crazyswarm for aerial swarm; Unitree Go1/Go2 in lieu of Spot for quadruped (still expensive but a fraction of Spot); TurtleBot/Jackal/printed bases for mobile.

### Step 7: Identify combinatorial / compositional opportunities

This is a defining feature of the robotics survey. Beyond synthesizing what's been done, **explicitly enumerate pairs/triples of {method × sensor × dataset × platform × task} that have not been combined and where the combination is plausibly fruitful**. Be specific about *why* the gap exists (is it cost? is it that the labs that own the method don't own the hardware? is it that the dataset hasn't been released?). The user is hunting for tractable, defensible research bets — surface them.

### Step 8: Flag open-source capability gaps

If the literature names something (a benchmark, a baseline, a sensor model, a real-to-sim pipeline, a swarm controller) that has no good open-source implementation, list it explicitly. The user may want to build it.

### Step 9: Write recommendations

This is the handoff to problem-spec. Each recommendation must be specific enough that the problem-spec skill can use it directly. Cite the source. Recommendations should be heterogeneous — at least one cheap/fast option, one ambitious option, one defensive "negative-result paper" option.

### Step 10: Be honest about gaps

If the literature is thin on the user's specific question, say so. Don't pad with weakly-related papers. A short, honest survey beats a long one that overstates its base.

## Indian context — how to navigate when triggered

When the user includes "Indian context" (or unambiguous equivalents — "in India", "for Indian deployment", "DST/ANRF funded"), the survey must shift its frame:

1. **Source list shifts**: add IISc RBCCPS, IIIT Hyderabad RRC, IIT Bombay/Madras/Delhi/Kanpur robotics groups, CAIR-DRDO, ARTPARK, TIH-iHub networks, ANRF/DST/MeitY funded project pages
2. **Hardware reality check**: assume Franka/Spot are import-cost-prohibitive for most groups; default to LeRobot SO-100, UR5e (locally available), Unitree Go2 (importable), Crazyflie, TurtleBot, Jetson Orin Nano / NX as default compute
3. **Deployment domains**: prioritize agri-robotics (sugarcane, paddy, horticulture), healthcare (surgical assistance, ASHA-worker support, prosthetics), last-mile (rural-road autonomy, monsoon/dust conditions), traffic (Indian traffic is famously out-of-distribution for SOTA driving stacks)
4. **Environmental robustness**: surface monsoon/dust/heat/glare as first-class evaluation conditions, not corner cases
5. **Datasets of Indian provenance**: include IDD (Indian Driving Dataset), Krishi-CV, any agri datasets, mention the gap where Indian deployment datasets are missing
6. **Funding and ecosystem**: name ANRF, Sangam, the iHub network, ARTPARK as the realistic funding and partnership routes

When Indian context is **not** triggered, do not import these framings — they would be noise.

## Citation discipline

Every claim about what a paper showed must be tied to that paper by author and year at minimum. Do not paraphrase results from memory — if you can't find the source, leave the claim out. Robotics literature contains a lot of folklore ("diffusion policy always beats BC", "sim-to-real is solved for locomotion", "VLAs zero-shot to any robot") that is more cited than supported; flag folklore explicitly when you find it.

When searching the web, follow the citation rules in the environment's search instructions — paraphrase, limit quotes, attribute claims.

## Anti-patterns

- **Producing an encyclopedic list with no narrative.** The user wants to know what to try.
- **Citing recent arXiv papers as established results.** Note the venue and review status.
- **Treating sim-only results as if they were real-world results.** Always flag the gap.
- **Hand-waving on costs.** If you mention a robot, name the price.
- **Ignoring failure modes.** They are the research opportunity, not a footnote.
- **Treating the Indian context as cosmetic.** When it's triggered, it must change the survey's substance — sources, hardware, datasets, deployment framing.
- **Conflating multi-task with multi-agent.** Multi-task is one robot doing many things; multi-agent is many robots. Keep them separate.
- **Calling everything "VLA" or "world model".** Both terms are now overloaded; pin down what the paper actually does.

## Handoff

After the knowledge base is written, summarize for the user in 6–10 lines: scope, top 3 takeaways, the 2–3 recommendations most relevant to their next problem-spec, and any flagged open-source capability gaps. Then say:

> Knowledge base is at `robotics-knowledge-base.md`. The "Recommended starting points for problem-spec", "Combinatorial / compositional opportunities", and "Falsifiable hypotheses worth pursuing" sections are the natural inputs to the `robotics-problem-spec` skill when you're ready.
