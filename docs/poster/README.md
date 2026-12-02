# Current A0 Poster

This is the sole published poster: the selected seven-section, block-pseudocode version. Older layouts are archived locally outside the repository under `/home/pham156/poster_archive/math-reasoning-agent/20261202/`. The legacy `docs/poster_mathematical/` and `docs/poster_story/` folders are ignored and must not be published.

- [Print-ready PDF](research_poster.pdf)
- [PNG preview](research_poster.png)
- [Editable SVG](research_poster.svg)
- [Presentation script](presentation_script.md)

A0 landscape, 1189 x 841 mm; print at actual size. The unchanged Purdue logo in `assets/` remains Purdue's trademark.

## Story

1. Motivation and setup: accuracy, reliability, transfer and cost; model and dataset splits.
2. Methods: block-connected pseudocode for GRPO, Dr. GRPO and RFT; no redundant methods table.
3. Matched optimization: development accuracy across five learning rates and training reward/length comparisons. The rate table is frozen in `source_data/matched_learning_rates.json`.
4. Training controls and dynamics: reward, sampling, KL and clipping tables; reward, mixed-reward groups, entropy and response-length plots.
5. Generalization: algorithm, checkpoint and MATH-500 difficulty tables, category heatmap and aligned RFT output-cost comparison. Difficulty counts and source locations are frozen in `source_data/math500_difficulty.json`.
6. Reliability: oracle pass@k, length distributions, sampled diagnostics and problem migration.
7. Inference: voting accuracy and token-ratio table, temperature/selection controls, takeaways and future plan.

The two selected held-out MATH cases show a polynomial fix and probability regression. RFT returns 8 rather than 4 on the polynomial and correctly returns 9/34 on the probability case; both RFT outputs hit the token cap. These are illustrative paraphrases, not prevalence estimates. `reasoning_cases.json` and `rft_case_evidence.json` retain source details and exact excerpts; available scratch evidence is hash-checked during rebuilding.

Dev300 means 300 held-out MATH train problems disjoint from the 512 training problems; Dev100 is a fixed subset. AIME 2025+2026 is pooled over 60 problems. RFT and RL are not compute-matched. Oracle availability is not selected accuracy. Token ratios compare voting output tokens with the same policy's greedy output tokens, not input tokens, runtime or FLOPs.

## Rebuild

```bash
bash scripts/paper/build_poster.sh
# In the configured plotting runtime:
python -m scripts.paper.prepare_story_poster
```

The canonical generator reads the small frozen `source_data/evidence.json` and `source_data/plotted_data.csv`, then writes the current exports here. These are numerical inputs, not another poster version. Models, raw experiments, environments and caches remain on scratch. No training or jobs are launched. Legacy rendering uses ignored `local/poster_archive/` paths and cannot overwrite this poster.

The build validates complete curves/cohorts, source hashes, text bounds, plot/table overlaps, and method text containment inside each block. `evidence.json` records publication provenance; `inference_cost_table.csv` holds the four inference comparison rows.

## Training Budget Supplement

`training_budget_analysis.png` (also PDF/SVG) plots held-out accuracy and mixed-reward-group fraction against cumulative generated training tokens. The accuracy panel reuses the checkpoint evaluations; it is not an independent result. The mixed-group panel is reconstructed from all 8,192 saved responses and cross-checked against trainer logs; a compact version appears in Section 4 of the poster.

Mixed groups contain both correct and incorrect responses among four rollouts. Their fraction falls from 52.7% in the first data pass to 33.4% in the fourth. Total generated training tokens rise from 1.90 million after one pass to 6.54 million after four. This is repeated training on the same 512 problems, not an equal-budget curriculum or data-scaling experiment. Output-token counts exclude prompts, backward computation and evaluation.

Reconstruct with `python -m scripts.paper.prepare_training_budget` in the plotting runtime with the original scratch logs available. The small frozen `source_data/training_budget.json` and `training_budget_evaluations.csv` retain the derived measurements and provenance.

## References

1. A. Yang et al. *Qwen2.5-Math Technical Report: Toward Mathematical Expert Model via Self-Improvement.* 2024. [arXiv:2409.12122](https://arxiv.org/abs/2409.12122).
2. D. Hendrycks et al. *Measuring Mathematical Problem Solving With the MATH Dataset.* 2021. [arXiv:2103.03874](https://arxiv.org/abs/2103.03874).
3. K. Cobbe et al. *Training Verifiers to Solve Math Word Problems.* 2021. [arXiv:2110.14168](https://arxiv.org/abs/2110.14168).
4. Z. Shao et al. *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* 2024. [arXiv:2402.03300](https://arxiv.org/abs/2402.03300).
5. Z. Liu et al. *Understanding R1-Zero-Like Training: A Critical Perspective.* 2025. [arXiv:2503.20783](https://arxiv.org/abs/2503.20783).
