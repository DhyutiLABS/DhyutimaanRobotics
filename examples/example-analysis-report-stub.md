# Robotics Analysis Report: Bimanual Cloth Folding — Diffusion vs ACT on SO-101

> **Note**: this is an illustrative stub for the bundle's `examples/` directory. It shows the shape of `analysis-report.md` as produced by the `robotics-analysis-report` skill, with **fabricated numbers** for illustration only — no real experiment was run. Do not cite or reproduce these numbers as findings.

## 1. Headline
Diffusion policy reached **52% success on the joint-OOD split** (Wilson 95% CI 38–66%) vs ACT at **24%** (CI 13–40%), with the gap CI excluding zero — H1 confirmed. In-distribution, both policies reached the 75% threshold (H2 confirmed). The action-spectral ratio test (H3) is **inconclusive** — measured 1.7×, CI crosses the 2× threshold.

## 2. Hypothesis verdicts

| ID | Hypothesis | Intervention / split | Threshold | Measured (95% CI) | Verdict | Confidence |
|---|---|---|---|---|---|---|
| H1 | Diffusion ≥ 40% on OOD AND beats ACT by ≥ 15 pp | joint-OOD, 30 rollouts × 3 seeds | gap ≥ 15 pp | gap = 28 pp, CI [9, 47] | **confirmed** | multi-seed, hardware-validated, CI excludes zero |
| H2 | Both policies ≥ 75% in-dist | in-distribution | ≥ 75% | ACT 78% [62, 88], diffusion 84% [69, 92] | **confirmed** | multi-seed |
| H3 | ACT action-spectrum ≥ 2× diffusion above 5 Hz | identical rollouts | ratio ≥ 2× | 1.7× [1.2, 2.4] | **inconclusive** | CI crosses threshold |

## 3. Training curves: what they say and what they hide
- Both losses plateau cleanly by ~50k steps; no divergence between train and val.
- No suspicious sudden-jump in success curves — they rise monotonically and saturate.
- Diffusion validation loss is noisier than ACT (expected given the denoising objective); not a red flag.
- **No mode-collapse signature** in either policy.

## 4. Evaluation breakdown by split

| Split | n_rollouts | n_seeds | ACT success (CI) | Diffusion success (CI) |
|---|---|---|---|---|
| in_distribution | 90 | 3 | 78% [62, 88] | 84% [69, 92] |
| ood_new_texture | 90 | 3 | 28% [16, 45] | 56% [40, 70] |
| ood_new_lighting | 90 | 3 | 33% [20, 50] | 58% [42, 72] |
| joint OOD (both) | — | — | 24% [13, 40] | 52% [38, 66] |

Per-seed dispersion is moderate (ACT seeds: 22%, 25%, 27% on joint OOD — clustered; diffusion seeds: 47%, 52%, 58% — clustered). No single-seed-win flags.

**OOD-split stress test**: in-dist 78–84% vs joint-OOD 24–52% — the OOD splits are demonstrably shifting the distribution, gap ≥ 25 pp on both policies. The OOD design is doing its job.

## 5. Failure modes observed
- **Wrist-cam occlusion** when cloth occludes the wrist cam during the lift phase — observed in ≈ 20% of ACT failures, ≈ 12% of diffusion failures. Diffusion's longer chunk horizon may help here.
- **Action-chunk-too-short for unfold-and-flatten** — clearly visible in ACT failure rollouts; suspected major contributor to its OOD drop.
- **Operator-cueing**: pre-run protocol mandated operator out of frame for OOD eval; safety log confirms operator was outside the camera footprint for all OOD rollouts.
- **No cloth-in-the-air singularities** observed.

## 6. Ablation matrix cross-check
Spec section 14 ran cells {ACT, 8, on}, {diffusion, 16, on}, {diffusion, 16, off}. Results:

| Cell | In-dist success | Joint OOD success |
|---|---|---|
| ACT, h=8, wrist on | 78% | 24% |
| diffusion, h=16, wrist on | 84% | 52% |
| diffusion, h=16, wrist off | 71% | 35% |

The wrist-off comparison suggests wrist cams contribute ~17 pp of OOD success on diffusion — non-trivial. This generates a new candidate hypothesis for the next iteration.

## 7. Sim-to-real gap analysis
Not applicable — this study was hardware-only by design.

## 8. Multi-agent / swarm analysis
Not applicable.

## 9. Compositional / multi-task analysis
Not applicable.

## 10. Runtime / deployment evaluation
Per the spec, this section was N/A — algorithmic study only. **No deployment claims are made or supported by this run.**

## 11. Safety review
- 4 workspace-clamp events across all 540 rollouts; all on ACT runs, all during early-episode initialization
- 0 e-stop events
- 1 RealSense-stream drop (recovered automatically by software retry)
- Pre-run checklist completed for 8 of 8 sessions
- Note: zero workspace clamps on diffusion policy runs may indicate smoother actions, not a safety issue.

## 12. Comparison to baselines and prior work
- Bridge: Chi et al. (2023) report diffusion policy at 70%+ on tabletop tasks; this study's 52% on joint OOD is below their headline but their headline is **in-distribution** — apples-to-oranges.
- Bridge: Zhao et al. (2023) report ACT at 80%+ on in-distribution bimanual tasks; this study's 78% in-distribution matches.
- **There is no comparable bimanual cloth + OOD benchmark in the published literature** — this study is filling a gap.

## 13. Cost / compute / time accounting
- Hardware spend: ₹118 000 actual vs ₹120 000 budget (under budget by 2%)
- Training compute: 5.2 hours per policy on M5 Pro MPS; ~3.0 GPU-hours total
- Data collection: 3.5 hours of operator time; 2 operators round-robin
- Indian-context note: total study cost INR ~₹150 000 including operator hours at standard lab rates

## 14. Provenance and reproducibility check
- `git_sha` recorded; `git_dirty: false` — clean tree ✓
- `dataset_hash` recorded ✓ (SHA-256 over the LeRobot dataset manifest)
- `seed_manifest`: [0, 1, 2] for each policy — 3 seeds, the floor of acceptability
- env: Python 3.11.8, torch 2.4.1, MPS backend, macOS 14.5
- Started 2026-05-28, finished 2026-05-31

## 15. Statistical reporting honesty check
- 3 seeds — at the lower edge of acceptable; not generous
- Wilson 95% CIs applied per-split per-policy ✓
- Mean reported, not best-of ✓
- OOD splits defined in the spec before any training began ✓

## 16. What this run does NOT tell us
- It does not transfer outside this single lab. Lighting, table texture, and operator-skill are all fixed factors.
- It does not test cloth other than this one 50 cm × 50 cm towel.
- It does not measure runtime / deployment behavior.
- It does not test tactile or contact-rich variants.
- It does not address fold sequences > 2.
- It does not address shiny or stretchy textiles.
- It does not resolve H3 — the action-spectrum claim remains open.

## 17. Recommended next steps
1. **Add tactile (AnySkin) on a single SO-101 fingertip and re-run the OOD evals** — tests whether tactile closes the OOD gap further; spec section 16 already names this as a deferred extension. Estimated additional spend ≈ ₹15 000.
2. **Resolve H3 with a larger n** — increase rollouts from 90 → 270 per policy to tighten the spectral-ratio CI. No new spend, only time.
3. **Cross-cloth study** — extend to 3 cloth geometries (towel, T-shirt, scarf) to test geometry-OOD. New demonstrations required.
4. **Real-to-sim follow-up via DhyutimaanCV** — scan the lab with 3DGS, train in sim-augmented mode, test whether data efficiency improves; lives as a cross-bundle next step.
5. **Publish the dataset** to LeRobot Hub with manifest hash. Identified in spec section 17 as the OSS deliverable.

## 18. Suggested artifacts to ship
- Trained diffusion-policy checkpoint with `config.yaml`
- Cleaned 100-demo dataset with manifest hash and provenance metadata
- The vision-based cloth-fold success classifier (standalone)
- Loss curves, success-by-split plot, per-cell ablation table
- Reproducibility README citing provenance block

## 19. Open questions for the user
- The wrist-off ablation suggests wrist cams matter — should we promote this from ablation to a primary hypothesis in the next iteration?
- The Wilson CI for H1's gap [9, 47] is wide. Are we satisfied with H1 confirmed, or do we want to tighten by re-running with more seeds before publication?
- The 4 workspace clamps on ACT — should we audit those rollouts to confirm they didn't materially affect the success label?
- For the published dataset, do we want to anonymize the operators or attribute by name?
