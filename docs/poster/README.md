# A0 Research Poster

The mathematical, implementation-focused version is now the default poster, replacing the previous version on December 1, 2026. A0 landscape: 1189 x 841 mm. Authors: Tuan Minh Pham, Tri Vo, Yahor Lechanka.

## Files

- [Print-ready PDF](research_poster.pdf)
- [PNG preview](research_poster.png)
- [Editable SVG](research_poster.svg)
- [Presentation script](presentation_script.md)
- `evidence.json`: source hashes, validated tables, and scope.
- `plotted_data.csv`: observations used in the figures.

Print the vector PDF at actual size. The unchanged Purdue logo in `assets/PU-H-Full-RGB.png` remains Purdue's trademark.

## Story

1. Goal, hypothesis, reward, and GRPO / Dr. GRPO / RFT objectives.
2. Experiment design, model, datasets, and training controls.
3. Main 128-update algorithm comparison.
4. Reward, sampling, KL, and clipping ablations; RFT efficiency comparison.
5. Matched learning-rate comparisons.
6. Training dynamics through 512 updates.
7. Oracle pass@k and response-length distributions.
8. Greedy checkpoint accuracy across development and external benchmarks.
9. Sampled reliability, diversity, response length, and token-cap hits.
10. Problem-level migration and mathematical-category accuracy.
11. Inference temperature, candidate selection, token cost, and future experiments.

Dev300 means 300 held-out MATH training-split problems, disjoint from the 512 training problems. Dev100 is a fixed subset. The study uses Qwen2.5-Math-1.5B base with full-parameter updates. RFT imitates retained correct model responses and is not compute-matched to RL. Human-solution SFT results are omitted. AIME 2025 and 2026 are pooled over 60 problems. NR means not run.

Oracle pass@k measures correct-answer availability, not selection accuracy. Section 8 uses greedy accuracy throughout. Confidence intervals describe uncertainty across problems, not training seeds. Runtime comparisons are observational, not controlled hardware speedups.

## Rebuild

```bash
bash scripts/paper/build_poster.sh
```

The generator now uses this layout by default. `--mathematical` remains compatible and writes the same layout to the alternate folder. The build uses the existing scratch container runtime, validates source hashes and 107 shared ledger metrics, and checks layout bounds and overlaps. No training or Slurm submission is performed. Models, raw results, environments, and caches remain on scratch; small publication exports stay in home.
