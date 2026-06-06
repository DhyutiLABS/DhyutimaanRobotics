# Robotics Literature Survey: Bimanual Imitation Learning for Deformable Manipulation

> **Note**: this is an illustrative stub for the bundle's `examples/` directory. It shows the shape of `robotics-knowledge-base.md` as produced by the `literature-survey-robotics` skill. Real survey content is denser and more thoroughly cited.

## Scope
Queried: bimanual imitation learning, ALOHA-class platforms (including LeRobot SO-100/SO-101 derivatives), diffusion policy and ACT, deformable manipulation (cloth, garment, rope), demonstration scaling laws, evaluation protocols for tabletop imitation. **Indian context lens was applied**: hardware availability and pricing reflect Indian import realities, INR pricing alongside USD where relevant.

## Headline findings
- For bimanual imitation on cheap arms (SO-100/101), **action-chunked policies (ACT, diffusion policy) are the consensus baselines**; vanilla BC underperforms by a margin large enough to flag.
- Diffusion policy edges ACT on tasks with multimodal demonstration distributions; **the gap is small when demos are single-mode** and is not consistently > 10 pp on tabletop benchmarks.
- **Deformable evaluation is benchmark-thin** — LIBERO and ManiSkill don't cover cloth well; most cloth papers ship custom evals, making cross-paper comparison invalid.
- Demonstration scaling on bimanual cloth is **sub-linear past ≈ 100 demos** on a single task; collecting 500 demos is usually wasteful versus 100 + a stronger architectural prior.
- **OOD evaluation is rare**; most ALOHA-class papers report in-distribution numbers only, which is the literature's biggest under-claim.

## Taxonomy of relevant work

**Action-chunked imitation**
ACT (Zhao et al., 2023), Diffusion Policy (Chi et al., 2023). Both adopt chunked action prediction over a horizon of 8–16 steps to combat covariate shift. Diffusion policy uses a denoising prior; ACT uses a VAE. Both ship LeRobot-compatible implementations.

**VLA / generalist policies**
Open-X Embodiment / RT-X (2023), OpenVLA (Kim et al., 2024), Octo (2024), RDT-1B (2024), π0 / π0.5. Each claims zero-shot transfer across a varying set of embodiments. **Replication status is uneven** — third-party teams report substantially lower zero-shot performance than the original papers.

**Demonstration scaling**
A small literature including the original ALOHA paper and the Mobile ALOHA follow-up. Consensus is that returns diminish past ~50 demos per task on tabletop and ~150 per task on mobile. **The Indian-context demonstration-cost calculation is favorable** — operator hours are cheap, but the demonstration-quality ceiling on inexperienced teleoperators is real and under-studied.

## Findings by task / capability

**Bimanual cloth folding specifically**
Folding has been shown on ALOHA in lab settings; few papers test OOD. Failure modes documented: shock-load failure on stiff fabrics, wrist-cam occlusion when cloth occludes itself, action-chunk-too-short on the unfold-and-flatten subphase.

## Dataset and benchmark landscape

| Benchmark | Modality | Tasks | Scale | Caveat |
|---|---|---|---|---|
| LIBERO | sim | 130 | curated | tabletop only, overfit risk |
| ManiSkill3 | sim | 30+ | scalable | GPU-required |
| RLBench | sim | 100 | curated | aging, sim-only |
| RoboCasa | sim+real | many | curated | newer, less validated |
| DROID | real | many | 76k episodes | crowdsourced, quality varies |
| LeRobot Hub | real | growing | community | provenance heterogeneous |
| ALOHA datasets | real | bimanual specific | small per task | lab-specific |

There is **no clean bimanual cloth-folding benchmark** at v0 of this survey — a gap.

## Hardware deep dive

**LeRobot SO-100 / SO-101**
~$400/arm (~₹35 000), 6 DOF, fully open-source hardware and software stack via the LeRobot project. Two-arm setup ≈ ₹70 000. Importable into India without major friction.

**ALOHA / ALOHA 2**
~$20–40k for a full bimanual setup; not realistically importable for most Indian labs at standard budgets.

**RealSense D435i**
~$300 (~₹30 000); commonly available in India.

**AnySkin tactile**
~$100 per fingertip pair (~₹9 000); shippable but slower lead times to India.

**Indian-market notes**: SO-100/101 BOMs (printed parts + servos) can be sourced locally for ~70% of the official kit cost if labs print and assemble themselves; this is a viable path for groups with maker-space access.

## Simulation landscape

Skipped — this study is hardware-first. See the swarm survey for the simulator comparison.

## Sensor modelling landscape

For tabletop bimanual with wrist + overhead RGB-D, sensor modelling is rarely the bottleneck — most studies use raw streams. Calibration drift is the silent killer; the literature under-reports calibration procedures.

## Multi-agent / swarm / hive-mind section
Not applicable to this survey.

## Compositional / multi-task / chaining section
Skill chaining for bimanual cloth (fold-then-stack-then-store) is an open frontier; few real-robot validations.

## Foundation-model section
OpenVLA, RDT-1B, π0/π0.5 are the contenders. Notable: **none of these have been validated on SO-100/101 specifically as of the survey date** — fine-tuning from these checkpoints to SO-101 is an unstudied path.

## Runtime / deployment landscape
Not the focus of this study. Most published bimanual cloth work runs on a workstation-class GPU at training time and uses the same machine at eval — deployment-time numbers are largely absent from the literature.

## Common failure modes documented in the literature
- Covariate shift / compounding error in vanilla BC (Ross & Bagnell, 2010); chunking partially mitigates
- Wrist-cam occlusion on cloth (anecdotal in ALOHA discussions)
- Demonstration noise dominating policy at small N
- Operator-cueing during eval (rarely audited in published work)

## Open problems and contested points
- **Does diffusion policy actually beat ACT?** Outside multimodal-demo settings, no clear win.
- **Do VLAs zero-shot to new robots?** Original-paper claims are not consistently replicated.
- **How does demonstration quality compare to demonstration quantity?** Almost no controlled study.

## Falsifiable hypotheses worth pursuing
- *On bimanual cloth folding with 100 SO-101 demonstrations, diffusion policy beats ACT by ≥ 15 pp on a held-out lighting + texture OOD set.*
- *Wrist cameras contribute > 10 pp of success on bimanual SO-101 cloth folding versus overhead-only.*
- *Tactile sensing on the fingertips reduces failure rate on slippery cloth by ≥ 30%.*

## Combinatorial / compositional opportunities
- **Diffusion policy + tactile + cheap arms** is not yet validated as a combination — the labs that have diffusion policy code typically use Franka arms; the labs running SO-101 mostly stick to ACT.
- **3D Gaussian Splatting of the lab + sim-augmented training** is a CV ↔ Robotics synergy that's plausible but not yet executed for cloth.
- **VLA fine-tune to SO-101** — open path.

## Open-source capability gaps
- A clean bimanual cloth-folding dataset on SO-101 at the LeRobot Hub.
- A reusable vision-based cloth-fold success classifier.
- A standardized cloth-OOD eval protocol — textures, lighting, geometries.

## Indian context
- **Active Indian groups**: IIIT Hyderabad's RRC (manipulation, navigation); IISc RBCCPS (cyber-physical systems including manipulation); IIT Madras and IIT Bombay (manipulation, prosthetics); ARTPARK (assistive); CAIR-DRDO (sovereign capability).
- **Funding**: ANRF (formerly SERB) is the broadest umbrella; DST, MeitY for application-specific; Sangam Initiative for industry collaboration; TIH/iHub network for translation.
- **Deployment-domain advantages**: agri-robotics (especially horticulture and high-value crops), healthcare manipulation (surgical assistance, ASHA-worker support), and last-mile in monsoon/dust conditions are areas where Indian groups have distinct problem statements.
- **Hardware reality**: Franka, Spot, ALOHA-class are import-cost-prohibitive for most groups; SO-101 + Unitree Go2 + Crazyflie are the realistic defaults. Jetson Orin Nano/NX is widely available.
- **Indian-provenance datasets relevant**: IDD (Indian Driving Dataset, navigation-adjacent); few for manipulation specifically — a gap.

## Implementation landscape
- **LeRobot** — primary for SO-100/101; ACT and diffusion policy ship as first-class policies; LeRobot Hub for datasets and checkpoints
- **robomimic** — secondary for RoboMimic-style datasets
- **OpenVLA training repo** — for any VLA fine-tune

## Recommended starting points for problem-spec
1. **Cloth folding ACT vs diffusion on SO-101 with mandatory OOD eval** — fills the benchmark gap and tests the contested ACT-vs-diffusion claim on a non-toy task. (Use this as the spec input; see `examples/example-spec-cloth-folding.md`.)
2. **Wrist-cam ablation on the same setup** — cheap, fills a recurring empirical question.
3. **Demonstration-quality vs quantity study** — under-studied area, low hardware spend per result.

## Cross-bundle synergies (Dhyutimaan family)
- **DhyutimaanCV** — for a follow-up real-to-sim study via 3DGS of the lab scene; for using DINOv3 or Theia as a frozen perception frontend.
- **DhyutimaanForensics** — if augmenting demos with internet video, run synthetic-frame detection first.
- **DhyutimaanPI** — for a learned-residual cloth dynamics model if the study later moves toward sim-augmented training.

## Sources
(Illustrative — real survey would have 30–60 sources here.)

1. Zhao et al., *ACT: Action Chunking with Transformers*, 2023.
2. Chi et al., *Diffusion Policy*, 2023.
3. Ross & Bagnell, *Efficient Reductions for Imitation Learning*, 2010.
4. LeRobot project documentation, 2024.
5. OpenVLA, Kim et al., 2024.
…
