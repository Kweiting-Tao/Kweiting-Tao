# Adam Lund Hedegaard

I studied biology in Shanghai and moved to Copenhagen for an MSc in bioinformatics. I submitted my thesis in December 2026 and expect to defend it in January 2027.

## [Which candidate came first?](https://kweiting-tao.github.io/thesis/)

At DTU Health Tech I compared two XGBoost models on 2,905 six-way ranking tasks. Adding structural information raised top-1 accuracy from **38.00% to 42.27%**. I wanted to know what that meant for someone who needed to act on the first result.

[![My thesis chart comparing top-1 accuracy and ranking AUC](https://kweiting-tao.github.io/thesis/ranking.png)](https://kweiting-tao.github.io/thesis/)

I used Codex and Claude Code to help write and debug Python. I checked the new Snakemake workflow against the original scripts. Every numerical value I compared matched across 41,480 file comparisons.

[Two thesis figures and what I learned](https://kweiting-tao.github.io/thesis/) · [One-page PDF](https://kweiting-tao.github.io/thesis/Adam_Lund_Hedegaard_Thesis_Results.pdf)

## A separate Python project at KU

Most of my public code is in [tcr-epitope-predict](https://github.com/Kweiting-Tao/tcr-epitope-predict). It started as coursework. I later added a Python command-line interface, tests and a Docker build.

- [Two tests for missing input](https://github.com/Kweiting-Tao/tcr-epitope-predict/blob/050c7fc302a62a6c204bc7d7923e912ec87c9d59/tests/test_cleaners.py#L19-L26). An empty string and a missing value should give the same result. [CI run](https://github.com/Kweiting-Tao/tcr-epitope-predict/actions/runs/50979756710)
- [Model evaluation](https://github.com/Kweiting-Tao/tcr-epitope-predict/blob/050c7fc302a62a6c204bc7d7923e912ec87c9d59/README.md#evaluation-summary). ROC-AUC was about 0.94 on a random split and 0.49–0.52 on a separate set of 986 pairs that included constructed negatives.

I’ve also worked on R&D portfolio reporting at Boehringer Ingelheim in Shanghai.

[Project notes](https://kweiting-tao.github.io/) · [LinkedIn](https://www.linkedin.com/in/kweiting-tao/)
