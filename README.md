# Reinforcement Learning — AIRINA Labs

A Quarto-based course site for **Reinforcement Learning**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/reinforcement-learning/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/applied/apprentissage-renforcement/>
- **Sister sites**: [DL](https://airina-labs.github.io/deep-learning/) · [ML](https://airina-labs.github.io/machine-learning/) · [NLP](https://airina-labs.github.io/nlp/) · [MLOps](https://airina-labs.github.io/mlops/) · [TDA](https://airina-labs.github.io/tda/) · [Linear Algebra with Julia](https://airina-labs.github.io/linear-algebra-julia/) · [Numerical Analysis with Python](https://airina-labs.github.io/numerical-analysis-python/)

## Structure

```
.
├── index.qmd
├── about.qmd
├── lectures/   # RL problem · DP · TD learning · Policy gradients · Deep RL
├── labs/       # Q-learning on FrozenLake, with value-iteration ground truth
├── resources.qmd
├── assets/styles.css      # RL-ocean + coral
├── _quarto.yml
└── .github/workflows/publish.yml   # Python + numpy/matplotlib/gymnasium → gh-pages
```

## Local development

```bash
pip install quarto-cli numpy matplotlib gymnasium stable-baselines3 torch
quarto preview   # live reload
quarto render    # one-shot
```

## Licence

Content: CC BY 4.0 · Code: MIT

## Citation

```bibtex
@misc{airina2026rl,
  title        = {Reinforcement Learning},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/reinforcement-learning/}}
}
```
