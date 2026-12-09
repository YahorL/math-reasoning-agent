# Final Report Draft

IEEE conference-style draft, first written November 15, 2026 and updated December 8, 2026. Focuses on GRPO and Dr. GRPO, no-RL/SFT/RFT controls, training and reward ablations, longer training, exploration, AIME transfer, paired intervals, the strict grading audit, and test-time selection.

- [Draft PDF](final_report.pdf)
- [LaTeX](main.tex)

Compile `main.tex` with the standard IEEEtran class. Table inputs live in `generated/` (produced by `scripts/paper/prepare_final.py`) and `supplement/` (hand-maintained tables added on December 8, transcribed from `docs/results_compendium/results_ledger.json` and `docs/poster/source_data/`; they supersede the generated method, learning-rate and external-selection tables). Two dense-training vector figures are in `figures/`; raw scratch outputs are not required for compilation. Rerunning `build_final.sh` regenerates only `generated/`.

The draft is a dated, deliberately narrower snapshot than the [results atlas](../results_compendium/completed_results.pdf). In particular, its frozen follow-up export omits a consensus cohort recovered later. Do not treat that earlier omission as evidence that the later validated cohort failed.

The November 15 sources compiled to ten pages; the December 8 additions lengthen the draft. Existing IEEE float/paragraph underfull-box spacing warnings remain; there are no missing assets or unresolved references.

`scripts/paper/build_final.sh` regenerates evidence and figures before compilation and therefore requires the original saved studies, isolated runtimes and Tectonic. For editing the included manuscript without that evidence, compile the supplied LaTeX directly instead.
