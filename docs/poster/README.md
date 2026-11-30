# A0 Research Poster

One-page A0 landscape research poster, 1189 × 841 mm (46.81 × 33.11 inches), for the matched Qwen2.5-Math-1.5B mathematical RL study. Authors: Tuan Minh Pham, Tri Vo, Yahor Lechanka. This is a scientific poster, not an IEEE two-column paper.

## Exports

- [Print-ready vector PDF](research_poster.pdf)
- [PNG preview](research_poster.png)
- [Editable SVG](research_poster.svg)
- [Presentation script](presentation_script.md)
- Generator: `scripts/paper/prepare_poster.py`

Print the PDF at **actual size / 100%**, without fit-to-page resizing. The PDF preserves text and plots as vectors; SVG preserves editable text using DejaVu Sans. PNG is a preview, not the preferred large-format printing source. The unchanged horizontal Purdue logo is bundled in `assets/PU-H-Full-RGB.png`, extracted from the [official logo download](https://www.purdue.edu/brand-studio/brand/logos-usage/); it remains Purdue's trademark.

## Current Snapshot: November 28

The opening reserves short, labeled space for the goal/hypothesis and implementation/data, before the training flow and results.

Main gains now include paired-bootstrap 95% intervals; the sampled-distribution caption highlights reduced token-cap hits. No additional AIME interpretation is added. The speaking script matches these changes.

The main table pools AIME 2025+2026 over 60 problems; separate year columns are omitted. Historical LR1e-6 GRPO/Dr.GRPO arms remain NR (not run), not zero. Complete raw shards validate the pooled SFT/Dr.GRPO scores; the checkpoint table also shows pooled AIME mean@8/pass@8. The SFT/RFT note distinguishes 512 human targets from 967 verified model responses from 377 problems. The matched follow-ups use three passes, corresponding to 96 SFT and 183 RFT optimizer updates; these are not compute-matched or fully tuned alternatives to RL.

Section 11 now separates two Dev100 inference plots: temperature versus fixed-order eight-candidate voting accuracy, and candidate budget versus selection rule at the fixed GRPO-256/T=0.4 condition. The latter averages saved-candidate subsets and order retrospectively; it is not an external benchmark result. Both panels are checked against the master ledger. The build checks 107 shared metrics; 37 focused tests pass. The heatmaps are shortened to preserve the A0 layout, with a concise three-line conclusion.

The story now runs from outcome-only RL gains, through matched optimization and supervision controls, to transfer, sampled coverage and inference cost. The fixed full-RFT arm replaces development-max arm selection. The supervision table shows only fully evaluated human-target and RFT controls; incomplete LoRA/filtered arms are not presented as completed results. Small qualitative examples distinguish genuine mathematical fixes, formatting/termination changes and correct answers with invalid reasoning.

All twelve follow-up conditions are now represented after the recovered MATH-500 condition passed 500-problem/eight-candidate raw validation. At 512 updates, external MATH-500 voting is 71.2% versus 70.4% greedy at 7.89x completion-token cost; GSM8K is 86.0% versus 85.0% at 8.43x. The main table retains historical grading and reports pooled AIME 2025/2026 over 60 problems. Historical statements below excluding that recovered condition are superseded by this snapshot.

Section 7 uses complete Dev100 pass@k curves for k=1--8 and smoothed response-length distributions, comparing the base policy with GRPO at 128/256/512 updates. Every policy has the same 100 problems and 800 saved responses at T=1. Pass@k is the exact subset estimator, not selected-answer accuracy. Length curves use 100-token bins for non-truncated responses, normalized by all 800; separate hatched bars show cap hits, and medians include all responses. Section 9 reports all-eight-correct/all-eight-wrong fractions, answer entropy, mean length and truncation rather than repeating curve endpoints. The now-completed dense trajectory is not plotted here; historical descriptions of the old section 7 below are superseded.

The complete-results PDF was reviewed as the master reference. Each build now cross-checks 107 shared benchmark, optimizer, reward, supervision, exploration and inference-choice metrics against its ledger and records the PDF/ledger hashes in `evidence.json`. The focused poster retains GRPO/Dr.GRPO rather than importing every algorithm from the atlas. On November 28, 39 held project job/array IDs (79 tasks) were released on standby with dependencies preserved; no jobs were changed for this plot replacement. Release receipt: `results/poster_refresh_20261128/job_release.json`.

The A0 PDF, editable SVG and PNG preview include all four pass curves, four response-length distributions, cap-hit fractions, and both inference-choice panels exported to `plotted_data.csv`. Rebuild validates the recovered cohort in the original inference runtime before plotting, without training, host installs or new Slurm submissions.

## Structure (November 15 restructure)

The headline strip was removed at the user's request. Eleven sections in three columns: (1) setup, (2) main results table (base, SFT, GRPO and Dr. GRPO at LR 1e-6 and 3e-6, GRPO at 512 updates; dev300, MATH-500, GSM8K-100, AIME 2025+2026), (3) why human-solution SFT failed and the RFT/LoRA 2x2 fix, (4) controls that did not beat the correctness-only anchor, (5) GRPO vs Dr. GRPO learning-rate table and matched training curves, (6) tuned GRPO training dynamics over 0-512 updates, (7) held-out accuracy every 16 updates from the deterministic replay, (8) longer training: development vs transfer, (9) what RL changes (sampled@1 vs pass@8, answer entropy, token budget, retention), (10) problem-level heatmaps, (11) test-time selection and takeaways.

Results from the November 15 jobs are read from their validated summaries when present (`sft_study_20261115`, `drgrpo_lr_20261115` and its `external/` evaluations, `aime_checkpoints_20261115`, `dense_replay_20261115/curve.json`). For unfinished campaigns, the offline completed-cohort audit can supply explicitly partial summary snapshots: only a complete dev300/MATH-500/GSM8K-100/AIME cohort receives a score. Missing cells print "...", not zero. Dense evaluation lines connect consecutive scheduled measured checkpoints only (16 updates for dev/GSM8K, 64 for MATH-500); missing scheduled evaluations break the line. `evidence.json` records `new_result_status` and hashes of audited raw sources. The layout audit rejects text outside A0, text overlapping charts/tables, overlapping charts, and body text overflowing its column. Scope rules are unchanged: GRPO and Dr. GRPO only, one fixed seed-0 reference run per condition, hyperparameters in tables.

## November 23 Completed Results

The refreshed figure contains 19 measured checkpoint positions: 19 complete dev300 cohorts, 18 GSM8K-100 cohorts, and six MATH-500 cohorts. Pending/held checkpoint gaps are not interpolated. The full 33-position campaign is not claimed complete. Dr. GRPO dev300 scores at LR1e-6/2e-6/3e-6 are68.3/71.3/68.7%; its LR3e-6 external scores are67.8% MATH-500,80.0% GSM8K-100 and5.0% pooled AIME. The external LR3e-6 run is a matched-LR comparison, not the best-development-LR model.

RFT full SFT has complete dev300/MATH-500/GSM8K/AIME scores70.7/61.8/72.0/8.3%; newer human-solution full SFT scores43.7/46.2/70.0/0.0%. Clean full-RFT has70.0% dev300 and75.0% GSM8K, but its488/500 MATH responses are not scored. LoRA dev/MATH cohorts remain incomplete and are not promoted to full-benchmark results. Seventeen complete SFT arm/benchmark cohorts are available. These are historical stored-grader results; no strict-grader scores are substituted, and higher pooled AIME scores from60 questions alone do not establish a reliable method ranking. User-held jobs remain held; no jobs are submitted, released, canceled or restarted by the refresh.

Refresh completed results and plot exports without a GPU:

```bash
bash scripts/rl/smoke_python.sh -m scripts.paper.refresh_completed
RL_SMOKE_PYTHON=/scratch/gilbreth/pham156/math-reasoning-agent/env/rl-plots/bin/python \
  bash scripts/rl/smoke_python.sh -m scripts.paper.refresh_completed --plot_only
bash scripts/paper/build_poster.sh
```

Standalone plot: [held-out accuracy PNG](../../figures/completed_evaluations/heldout_accuracy.png), [PDF](../../figures/completed_evaluations/heldout_accuracy.pdf), [SVG](../../figures/completed_evaluations/heldout_accuracy.svg). `figures/completed_evaluations/completed_evidence.json` contains source hashes, complete-cohort metrics and explicit incomplete status/counts. The refresh writes `summary_partial.json`/`curve_partial.json` beside the scratch campaigns, without replacing strict complete-only summaries or changing training/evaluation code. Malformed data and changed model paths, prompts, source IDs, frozen hashes or decoding settings fail validation rather than being silently labeled pending. Plotting and poster loading check the audit hashes again.

## New Inference Campaign

The temperature/token-cap campaign was incomplete in the initial poster. On November 13, all 52 inference tasks and the GPU smoke completed successfully. The separate scheduled summary job was initially pending, so the same validated aggregation/plotting command was run locally in the existing container. The scheduled summary subsequently completed with exit code 0:0 as well: all 54 tasks succeeded. All 28 conditions now have complete, validated results; no inference was rerun and no jobs were canceled or resubmitted.

The poster validates frozen cohorts, configs, candidate counts, model provenance and smoke evidence. The completed28-condition inference grid remains available in the report's tables. Development findings do not replace the external MATH-500/GSM8K results. Partial cohorts or unfinished sweeps remain rejected. Sparse temperature, token-budget and selection curves from the earlier poster have been removed.

The November15 follow-up adds eight complete prompt conditions and three complete external selection conditions. Step512 scores74/80/77% across original/reworded/concise instructions. Retrospective plurality reaches89.17% at step256/T0.4 when averaging candidate order, not a new fixed-order external accuracy. GSM8K strict-majority consensus scores86% versus85% greedy at8.43x completion-token cost. The incomplete step512 MATH-500 consensus condition is explicitly excluded per user instruction; the completed greedy headline remains70.4%. No failed-shard subset is plotted as a full benchmark.

## Rebuild and Provenance

```bash
bash scripts/paper/build_poster.sh
```

Uses the existing scratch plotting environment through the project Apptainer runner, without host package installation or GPU/training submission. The wrapper passes the snapshot date in America/Indianapolis explicitly; UTC generation timestamps remain separately identified in evidence. PDF/SVG/PNG and small evidence files live in home under `docs/poster/`; models, raw rollouts, datasets, environments and Matplotlib caches remain scratch. Generated poster exports are ignored by Git; the generator, tests and this README remain source files.

The build first validates follow-up raw data in the existing isolated inference environment via `scripts/paper/prepare_followup.py`, then loads its source-hash-checked JSON export in the plotting environment. It does not install inference packages into the plotting environment, change frozen campaign sources, or modify queued jobs.

`evidence.json` records source hashes, dimensions, panel count, filtered publication tables, inference status, the transition matrix and fixed-reference run metadata. `plotted_data.csv` contains each retained plot observation; hyperparameter comparisons are not plotted. Raw solutions remain in scratch. Historical model/replication results remain outside the focused publication without being deleted.

## Verification

The November23 refresh passes35 focused tests, Ruff, Python syntax/build and whitespace checks. A renderer audit rejects narrative text outside A0 or overlapping charts/tables. PDF inspection verifies one1189 ×841mm page; SVG is valid XML. The current11-section poster contains2153 exported plot observations, including raw policy loss, newly completed held-out checkpoints, and a transition matrix conserving100 questions. The updated first and second columns and standalone curve were visually inspected. PDF text and plot series were checked for excluded algorithms and seed-comparison presentation; hyperparameter controls remain tables. Earlier publication-scope verification passed51 tests before the November15 poster restructure; that historical panel count is not the current layout.
