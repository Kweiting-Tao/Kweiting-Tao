# Adam Lund Hedegaard

I’m a bioinformatics MSc student at the University of Copenhagen. I submitted my thesis in December and expect to defend it in January 2027.

Most of my public code is in [tcr-epitope-predict](https://github.com/Kweiting-Tao/tcr-epitope-predict). It started as coursework. I later added a Python command-line interface, tests and a Docker build.

I’d start with these two examples.

- [Two tests for missing input](https://github.com/Kweiting-Tao/tcr-epitope-predict/blob/050c7fc302a62a6c204bc7d7923e912ec87c9d59/tests/test_cleaners.py#L19-L26). An empty string and a missing value should give the same result. [CI run](https://github.com/Kweiting-Tao/tcr-epitope-predict/actions/runs/50979756710)
- [Model evaluation](https://github.com/Kweiting-Tao/tcr-epitope-predict/blob/050c7fc302a62a6c204bc7d7923e912ec87c9d59/README.md#evaluation-summary). ROC-AUC was about 0.94 on a random split and 0.49–0.52 on a separate set of 986 pairs that included constructed negatives.

The repository is separate from my thesis at DTU Health Tech. I’ve also worked on R&D portfolio reporting at Boehringer Ingelheim in Shanghai.

[Project notes](https://kweiting-tao.github.io/) · [LinkedIn](https://www.linkedin.com/in/kweiting-tao/)
