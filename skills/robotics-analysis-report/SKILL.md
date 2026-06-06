---
name: robotics-analysis-report
description: Analyze the output of a trained robotics / robot-learning run and produce a structured, adversarial report comparing results against the problem spec's hypotheses and success criteria. Use this skill whenever the user has finished training a robot policy and wants to know "did it work?", asks to "analyze", "review", "evaluate", or "report on" a robotics run, has a verification.json / training_log.csv / eval_log.csv / outputs/ folder from a robotics-scaffold run, wants ablation comparisons across runs (BC vs ACT vs diffusion, sim vs real, with vs without tactile, single-agent vs multi-agent), or wants a writeup of a completed robot-learning experiment. Be adversarial by design — flag inflated success rates, OOD splits that don't actually shift the distribution, sim-only claims masquerading as hardware-validated, lucky-seed effects, reward hacking, and hypothesis confirmations that look like coincidence. Output is analysis-report.md.
---

# Robotics Analysis & Report

This skill is the adversarial reader of robotics training output. Its job is not to celebrate that a policy reached high success in sim — it is to figure out whether the policy actually learned the right thing, whether the evaluation actually tested generalization, and to surface what *didn't* work as clearly as what did.

A good robotics analysis is suspicious by default. High sim success can mean the policy overfit to a fixed test set. Low sim-to-real gap can mean the sim was tuned until it matched the lab. A "successful" hypothesis can be confirmed by an OOD split that didn't actually shift the variable it claimed to. Multi-agent runs can succeed in sim and fall apart under realistic communication models. This skill exists to catch those patterns before they end up in a paper, talk, or grant report.

## When to use this skill

Trigger this skill when:

- A robotics run has produced `verification.json`, `training_log.csv`, and/or `eval_log.csv`
- The user asks "did the policy work?" or "how did training go?"
- The user wants to compare runs (ACT vs diffusion, with/without tactile, single vs multi-agent, sim vs real)
- The user wants a writeup of a completed experiment
- The user has a folder of robotics-scaffold outputs and wants the adversarial review

Do not trigger for active training questions (use `robotics-scaffold`), problem framing (`robotics-problem-spec`), or literature questions.

## Inputs

Expected inputs from a completed `robotics-scaffold` run:

- `problem-spec.md` — the spec; the report must compare results against its hypotheses and success criteria
- `robotics_run/outputs/training_log.csv` — per-iteration loss / return / learning rate
- `robotics_run/outputs/eval_log.csv` — per-rollout outcomes (split, seed, success, return, episode length)
- `robotics_run/outputs/verification.json` — the inter-agent contract, with hypothesis verdicts and split-level success
- `robotics_run/outputs/verification_real.json` (or `verification.json.hardware_validation`) — real-robot results, if any
- `robotics_run/outputs/plots/*.png` — any plots produced by `verify.py`
- `config.yaml` — the run config

If any of these are missing, ask the user before fabricating analysis. **Never produce numbers that aren't grounded in the input files.**

## Output: `analysis-report.md`

Always produce a single markdown file with this exact structure:

```markdown
# Robotics Analysis Report: <run name>

## 1. Headline
One sentence: did the run meet its success criteria, yes or no, with the key number(s) and the eval split they came from. Always quote the OOD-split number alongside the in-distribution number — never just the latter.

## 2. Hypothesis verdicts
A table with one row per hypothesis from the spec. Columns:
- Hypothesis (short)
- Intervention / split
- Predicted threshold
- Measured value (with 95% CI)
- Verdict (confirmed / refuted / inconclusive)
- Confidence note (single run / multi-seed / sim-only / hardware-validated / CI crosses threshold / suspected lucky seeds / OOD split too narrow)

## 3. Training curves: what they say and what they hide
- Loss/return trajectory summary
- Convergence: did the loss plateau, oscillate, diverge?
- For RL: return curve, episode length curve, entropy/KL if available
- For IL: train vs val loss, overfitting check
- Suspicious patterns to call out:
  - Loss collapse to a constant (mode collapse in BC)
  - Reward going up while episode length goes down (reward hacking or early termination exploit)
  - Long flat region followed by sudden jump (likely a single update on a small set of trajectories — fragile)
  - Validation diverging from train (overfit)

## 4. Evaluation breakdown by split
For each split in `verification.json`:
- N rollouts, N seeds
- Success rate with 95% CI
- Mean return, mean episode length
- Per-seed dispersion: are the seeds clustered or scattered? Single-seed "wins" should be flagged
- A specific check: **does the OOD split actually shift the distribution?** If the in-distribution and OOD success rates are within 5 percentage points, the OOD design is probably not testing what the spec said it tested. Call this out.

## 5. Failure modes observed
For each failure mode named in spec section 15 and any new ones inferred from the logs:
- What was observed (with evidence from logs / rollouts / plots)
- Whether it materially changes the verdict
- Categories to actively check: compounding error (success drop later in episode), covariate shift on OOD, reward hacking, BC mode collapse, exploration collapse, sim-to-real contact gap, multi-agent deadlock, communication-bandwidth failure, sensor calibration drift, action saturation, jerky motions, safety-limit hits, anomaly-detector false alarms.

## 6. Ablation matrix cross-check
- Read `verification.json.ablation_cells` and the spec's section 14 matrix
- Confirm every headline hypothesis maps to a specific cell (or named contrast between cells)
- Flag any cell that's claimed in the spec but missing in the run, or vice versa
- If the matrix is 2-D or 3-D, surface per-cell success in a small table and call out interactions (e.g., "chunk size mattered with diffusion but not with ACT")

## 7. Sim-to-real gap analysis (if applicable)
- Sim-only headline vs hardware headline (success rate)
- Per-split: where is the gap largest? Lighting? Contact? Pose distribution?
- If hardware n_rollouts is small (≤10): explicitly flag that the gap estimate is high-variance
- If sim metrics and hardware metrics use different success criteria, **the comparison is invalid** — flag this

## 8. Multi-agent / swarm analysis (if applicable)
- Coordination metric (formation error, coverage, completion time)
- Communication usage: bandwidth, latency, packet loss; was the realism axis exercised?
- Heterogeneity: did the policy collapse to a single role across agents?
- Deadlock and livelock counts in eval rollouts
- Scaling behavior: does adding agents help or hurt?

## 9. Compositional / multi-task analysis (if applicable)
- Per-task success rates
- Forgetting check: does training on the multi-task mix degrade single-task performance vs a single-task baseline?
- Language / goal conditioning: ablate it — does the policy still succeed with random goal tokens? If yes, the conditioning isn't being used.

## 10. Runtime / deployment evaluation
Read `verification.json.runtime`:
- Was latency actually measured on the deployment target, or only on dev hardware?
- Are p50 / p95 / p99 within the spec's section 12 budget? If p99 spikes above budget, what fraction of control cycles are affected?
- Memory peak and power vs budget
- If `runtime.measured == false` but the spec made a deployment claim, **flag this**: the claim is unsupported.
- Anomaly / OOD detector behavior at runtime — trigger rate; false-alarm vs true-alarm if known

## 11. Safety review (if hardware was used)
Read `verification.json.safety` and `outputs/safety_log.csv`:
- Envelope-breach count by category (workspace / joint / F/T / velocity)
- E-stop event count; root causes
- Did any breach occur during a "successful" rollout? — these need scrutiny; success classifier may be lenient on borderline trajectories.
- Were pre-run checks performed every session? (audit the log)
- Note: zero breaches is suspicious in early-phase HW work; either the envelope is too loose or it was disabled.

## 12. Comparison to baselines and prior work
- Re-state the spec's recommended baselines (from problem-spec section 7 or literature-survey notes)
- Compare measured values to those baselines
- If the run beats prior work, scrutinize: same data scale? Same eval protocol? Same OOD splits? Same n_rollouts? Robotics papers regularly compare across non-comparable evals — call this out where applicable.

## 13. Cost / compute / time accounting
- Compute used (GPU-hours or MPS-hours, wall-clock); compare to spec budget
- Data cost (number of demonstrations, operator hours, hardware time)
- For Indian context studies: re-state INR-equivalent cost where the spec did so
- Was the budget honored? If not, flag for the next iteration.

## 14. Provenance and reproducibility check
Read `verification.json.provenance`:
- Was `git_sha` recorded, and was the working tree clean (`git_dirty: false`)? Dirty trees are a reproducibility red flag.
- Was the dataset hash recorded? If not, the run is not byte-reproducible.
- Was a seed manifest recorded? If only one seed appears, all multi-seed claims are bogus.
- Were env versions (torch, cuda/MPS, OS) recorded? These often explain "why doesn't this work on my machine".

## 15. Statistical reporting honesty check
- Number of seeds — fewer than 3 is fragile in robotics
- CI method (bootstrap, t-interval, Wilson) and whether it was applied per-split
- Whether reported numbers are mean ± std, median, or best-of — best-of is misleading
- Whether OOD splits were defined and held out *before* training, or chosen post-hoc

## 16. What this run does NOT tell us
A short, honest list. Examples: it doesn't transfer outside this lab; it doesn't tell us about long-horizon tasks; it doesn't tell us anything about the no-language baseline; it doesn't quantify failure cases on contact-rich phases; latency was not measured on the deployment target. **This section is mandatory — leave it in even when short.**

## 17. Recommended next steps
3–5 specific suggestions, each one with a target hypothesis and the minimum experiment that would address it. Prioritize:
- Cheap experiments that would refute the strongest claim
- OOD-split fixes if the current OOD design didn't actually shift the distribution
- Hardware validation steps if the run is sim-only
- Runtime measurement on the actual deployment target if it was skipped
- Open-source artifacts to ship (datasets, baselines, sensor models)
- Cross-bundle follow-ups (e.g., DhyutimaanCV for real-to-sim, DhyutimaanForensics for demo-data hygiene)

## 18. Suggested artifacts to ship
- The trained checkpoint and config (always)
- Cleaned dataset, if newly collected, with a manifest hash
- Plots in publication-ready form
- A short reproducibility README citing provenance metadata
- Any open-source capability gaps that were filled (these are research dividends; ship them)

## 19. Open questions for the user
A short list of questions that the analyst could not resolve from the artifacts alone — e.g., "Were the OOD-lighting evaluations done with the operator out of frame, or could the operator inadvertently have cued the policy?" "Were sim and real successes scored by the same classifier?" "Was the e-stop tested in the pre-run check or just assumed working?" These flag specification ambiguities for the next iteration.
```

## Workflow

### Step 1: Load and validate inputs

Read `problem-spec.md`, `verification.json`, `training_log.csv`, `eval_log.csv`, optionally `safety_log.csv`, `latency_log.csv`, and any plots. Check:

- Does `verification.json` validate against `references/verification.schema.json`? Run the validator; if it fails, stop and report.
- Do the splits in `verification.json` match the splits in the spec section 8?
- Are the hypothesis IDs and statements aligned with the spec section 9?
- Do the `ablation_cells` in `verification.json` cover the spec's section 14 matrix?
- Is `eval_log.csv` consistent with the aggregated numbers in `verification.json`? Recompute the aggregates from the raw log and flag any discrepancy ≥1 percentage point.

If anything is missing or inconsistent, surface that in section 19 of the report and do not fabricate values.

### Step 2: Re-derive the aggregates

Do not trust `verification.json` blindly. Recompute, from `eval_log.csv`:

- Per-split success rates and 95% CI (Wilson interval for proportions; stratified bootstrap if seeds are unequal)
- Per-seed success rates to surface seed dispersion
- Per-episode-half success (first-half vs second-half) to surface compounding error

Compare with `verification.json`. If they differ materially, report the recomputed numbers and flag the discrepancy.

### Step 3: Render the hypothesis verdicts

For each hypothesis in the spec:

- Find the matching metric in `verification.json` (or compute it from `eval_log.csv`)
- Apply the spec's threshold
- Verdict logic:
  - **Confirmed**: measured value passes threshold AND the 95% CI does not cross it
  - **Refuted**: measured value fails threshold AND the 95% CI does not cross it
  - **Inconclusive**: CI crosses threshold, or fewer than 3 seeds, or sample size too small for the threshold's tightness

Be strict on inconclusive: a 60% success rate with [40%, 80%] CI against a 50% threshold is **inconclusive**, not confirmed.

### Step 4: Read the training curves adversarially

Look for the suspicious patterns in section 3 of the output template. If `training_log.csv` shows the validation loss diverging from train loss while eval success is high, the eval set is probably leaking from training data — flag this as a critical finding.

For RL runs, check episode length and termination cause distributions. If "success" is being scored by an early termination that the agent learned to trigger trivially, that's reward hacking — flag.

### Step 5: Stress-test the OOD splits

The most common failure of robotics evaluation is OOD-in-name-only. For each OOD split:

- Was the OOD factor actually different from training?
- Is the success rate within 5 percentage points of in-distribution? If yes, either the policy generalized (good) or the OOD didn't shift (bad). Look at the spec's intended shift and at the data — which is it?
- If the OOD is "new room" but lighting and table-texture are similar, say so.

### Step 6: Sim-to-real and hardware validation review

If hardware was used:

- Were both sim and real scored by the same success classifier? If not, the comparison is not meaningful.
- Is the hardware n_rollouts ≥10? Below that, the sim-to-real gap estimate is high-variance.
- Were the hardware conditions (lighting, scene, operator) representative of the spec's claimed deployment context?

If hardware was not used but the user is making deployment claims, flag this explicitly in section 12.

### Step 7: Multi-agent / swarm / multi-task checks (if applicable)

Apply the relevant section. For swarm: check for deadlock counts, role collapse, scaling behavior, communication-model realism. For multi-task: check for forgetting and for unused conditioning.

### Step 8: Compare to baselines

Read the spec's section 7 and the linked literature-survey's recommended baselines. Compare the measured headline number to:

- The naive baseline (e.g., open-loop replay)
- The default-method baseline (e.g., vanilla BC if the method is diffusion)
- Any cited prior-work number — with a careful note on whether the eval protocols match. They usually don't.

### Step 9: Honesty check on statistical reporting

- Were ≥3 seeds used? If not, every claim is fragile — flag.
- Are CIs reported per split? Marginal CI over all splits hides per-split variance.
- Are best-of-k results being reported as headline? That's misleading.
- Were OOD splits defined before training or post-hoc? Post-hoc OOD selection is a form of leakage.

### Step 10: Write the report

Use the output template exactly. Be specific. Cite numbers and where they came from (`eval_log.csv:row 234`, `training_log.csv:step 50000`). Use absolute counts alongside percentages ("21 / 30 = 70.0% [Wilson 95% CI: 52.1%, 83.3%]"). Plots: reference them by filename; don't reproduce data verbatim.

### Step 11: Recommend next steps with target hypotheses

The recommendations section is a feeder back into `robotics-problem-spec` for the next iteration. Phrase each next step as a *new* falsifiable hypothesis with a *cheap* experiment that would address it. Prioritize experiments that would refute, not confirm, the strongest claim.

## Adversarial defaults

Be suspicious of any of the following without asking the user first:

- Headline success rate quoted on a single split — assume in-distribution unless explicitly named otherwise.
- A sim-to-real gap reported as "small" without per-split breakdown.
- VLA / language conditioning effects without an ablation showing the policy is actually using the language.
- Multi-task gains reported as average across tasks — the worst-task rate is often what matters.
- Swarm success without a communication realism check.
- Hardware results based on <10 rollouts.
- OOD splits with success rates indistinguishable from in-distribution — these often aren't OOD.
- "We beat prior work" claims without protocol parity.
- Loss curves with a sharp jump near the end (often a checkpoint cherry-pick).
- "Success" classifiers based on visual heuristics — they can mis-score.

## Anti-patterns

- **Celebrating high in-distribution numbers.** The OOD number is the headline.
- **Trusting verification.json blindly.** Recompute.
- **Skipping the "what this does NOT tell us" section.** It is the most important section in the report.
- **Producing a report that reads like a paper introduction.** This is an audit, not a press release.
- **Letting compositional / multi-task / multi-agent metrics hide behind marginal averages.**
- **Ignoring statistical fragility (low seeds, no CIs).** Call it out.
- **Comparing sim and real on different success classifiers.**
- **Recommending next steps that don't have a target hypothesis.**

## Handoff

When the report is written, summarize for the user in 6–10 lines: headline verdict, the strongest *and* weakest hypothesis, the most important failure mode observed, and the single most cost-efficient next experiment. Then say:

> Analysis is at `analysis-report.md`. The "Recommended next steps" section can be the input to a new `robotics-problem-spec` iteration when you're ready.
