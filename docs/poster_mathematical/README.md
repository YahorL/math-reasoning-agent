# Mathematical Poster Version

This layout is now the default poster in `docs/poster/`, replacing the previous version. Use the [current poster](../poster/research_poster.pdf) and [presentation script](../poster/presentation_script.md). This folder retains the alternate exports. Section 2 explains the shared source problems and RFT targets; a small table below the ablations compares RFT and GRPO response efficiency. Section 8 compares the base and GRPO checkpoints across development and benchmark datasets, including pooled AIME.

Section 1 follows the sample/grade/compare/update loop and compares the three training methods with explicit advantages and loss normalization. Section 3 presents the 128-update algorithm comparison; the 512-update results remain in Section 8. Section 4 defines temperature, group size, KL weight, and clipping once above compact ablation tables. The closing block lists planned data scaling, additional objectives, reward designs, and matched-budget studies.

Build in the configured project runtime with `python -m scripts.paper.prepare_poster --mathematical --snapshot_date YYYY-MM-DD`. The generated PDF, SVG, PNG, plotted data, and source evidence are stored in this directory. Input results and caches remain on scratch.
