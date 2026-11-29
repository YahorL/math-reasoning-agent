# A0 Poster Draft

One-page A0 landscape poster (1189 by 841 mm), snapshot dated November 28, 2026.

- [Vector PDF](research_poster.pdf)
- [Editable SVG](research_poster.svg)
- [PNG preview](research_poster.png)
- [Presentation script](presentation_script.md)

Print the PDF at actual size. The SVG contains editable text and vector graphics. The poster emphasizes GRPO/Dr. GRPO, SFT/RFT controls, optimization and reward ablations, training dynamics, checkpoint evaluation, exploration and inference-time selection.

Main gains include paired-bootstrap 95% intervals; the sampled-distribution caption highlights reduced token-cap hits. The speaking script matches these changes without additional AIME interpretation. The unchanged horizontal Purdue logo in `assets/PU-H-Full-RGB.png` comes from the [official logo download](https://www.purdue.edu/brand-studio/brand/logos-usage/) and remains Purdue's trademark.

The main table pools AIME 2025+2026 over 60 problems, without separate year columns; historical LR1e-6 arms remain NR (not run). Complete raw shards validate the pooled SFT/Dr.GRPO scores. The checkpoint table includes pooled AIME mean@8/pass@8. The matched SFT/RFT controls use three passes (96/183 optimizer updates), with different target counts and coverage; they are not compute-matched or fully tuned alternatives to RL.

The opening reserves short, labeled space for the goal/hypothesis and implementation/data, before the training flow and results.

Section 11 separates Dev100 temperature/voting and candidate-budget/selection-rule plots. The latter uses retrospective subset/order averages at GRPO-256/T=0.4, not external benchmark scores. The updated build checks 107 shared ledger metrics; 37 focused tests pass.

The document reports complete benchmark cohorts only. Section 7 replaces the incomplete checkpoint trajectory with pass@k curves and response-length ECDFs on the same 100 development problems and 800 responses per policy. Oracle availability, consistent success, generation cost and actual voting accuracy remain distinct. Its scope and snapshot differ from the broader completed-results atlas.

The narrative connects outcome-reward gains, matched optimization/supervision controls, transfer and sampled coverage, then inference cost. Full RFT is a fixed control, not the arm with the largest development score. The recovered MATH-500 eight-candidate voting cohort is validated and included: 71.2% versus 70.4% greedy at 7.89x completion tokens; GSM8K voting is 86% versus 85% at 8.43x. The complete-results atlas is the master reference; the build checks 107 shared metrics against its ledger and records the source hashes. Thirty-seven focused tests pass. No new training or inference was needed for these curves.

Generator: `scripts/paper/prepare_poster.py`; completed-cohort refresh: `scripts/paper/refresh_completed.py`. Rebuilding from experiment evidence requires the original scratch studies and isolated plotting runtime. The supplied PDF/SVG can be viewed and edited without those raw outputs.
