# A0 Poster Draft

One-page A0 landscape poster (1189 by 841 mm), snapshot dated November 28, 2026.

- [Vector PDF](research_poster.pdf)
- [Editable SVG](research_poster.svg)
- [PNG preview](research_poster.png)
- [Presentation script](presentation_script.md)

Print the PDF at actual size. The SVG contains editable text and vector graphics. The poster emphasizes GRPO/Dr. GRPO, SFT/RFT controls, optimization and reward ablations, training dynamics, checkpoint evaluation, exploration and inference-time selection.

The opening reserves short, labeled space for the goal/hypothesis and implementation/data, before the training flow and results.

Section 11 separates Dev100 temperature/voting and candidate-budget/selection-rule plots. The latter uses retrospective subset/order averages at GRPO-256/T=0.4, not external benchmark scores. The updated build checks 99 shared ledger metrics; 35 focused tests pass.

The document reports complete benchmark cohorts only. Section 7 replaces the incomplete checkpoint trajectory with pass@k curves and response-length ECDFs on the same 100 development problems and 800 responses per policy. Oracle availability, consistent success, generation cost and actual voting accuracy remain distinct. Its scope and snapshot differ from the broader completed-results atlas.

The narrative connects outcome-reward gains, matched optimization/supervision controls, transfer and sampled coverage, then inference cost. Full RFT is a fixed control, not the arm with the largest development score. The recovered MATH-500 eight-candidate voting cohort is validated and included: 71.2% versus 70.4% greedy at 7.89x completion tokens; GSM8K voting is 86% versus 85% at 8.43x. The complete-results atlas is the master reference; the build checks 99 shared metrics against its ledger and records the source hashes. Thirty-five focused tests pass. No new training or inference was needed for these curves.

Generator: `scripts/paper/prepare_poster.py`; completed-cohort refresh: `scripts/paper/refresh_completed.py`. Rebuilding from experiment evidence requires the original scratch studies and isolated plotting runtime. The supplied PDF/SVG can be viewed and edited without those raw outputs.
