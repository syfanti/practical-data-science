# Practical Data Science — Project Portfolio

Coursework projects from **Practical Data Science** (Πρακτική Επιστήμη Δεδομένων), part of my MSc in **Artificial Intelligence & Data Science** at the **Athens University of Economics and Business (AUEB)**.

The course covers the tools, best practices, and practical applications of theoretical results in data science, focusing on processing and leveraging various forms of data efficiently with Python.

## What I learned

Working through these projects, I built up a practical data science toolkit on top of my software engineering background:

- **Statistical analysis & inference** — correlation analysis (Pearson, with Bayesian evidence via `pingouin`), OLS regression, hypothesis testing, and interpreting confidence intervals, p-values, and Bayes factors rather than just reporting them.
- **Data wrangling at scale** — building multi-file pandas pipelines: loading and merging dozens of heterogeneous CSVs, grouped aggregations, indicator transformations, multi-index tables, and reproducing publication-quality tables and figures from a Nature paper.
- **End-to-end machine learning** — feature engineering grounded in domain theory, model selection with cross-validation and randomized hyperparameter search, out-of-fold evaluation, permutation importance, and combining cognitive/behavioral models with ML for hybrid prediction.
- **Reproducibility & communication** — fixed random seeds, leakage-free evaluation, and presenting results so that methods and conclusions can be followed and verified by others.

## Projects

### [01 — Age & Gender Associations in GPT-2's Representations](01-gpt2-representation-bias/)
An analysis of social bias in language model representations. Using mappings of GPT-2 Large's internal representations onto age and gender dimensions (3,495 social categories), I quantify the association between the two dimensions — finding a strong correlation (r ≈ 0.87, decisive Bayesian evidence) — and reproduce the paper's publication-quality visualizations of where social categories (e.g., "chairman of the board", "intern", "secretary") fall in the age–gender space.

**Tools:** pandas, scipy, pingouin, statsmodels, seaborn, matplotlib

### [02 — Doughnut of Social and Planetary Boundaries](02-doughnut-of-boundaries/)
A reproduction of key analyses from Fanning & Raworth's 2025 *Nature* paper on "Doughnut Economics" — tracking 35 indicators of social deprivation and ecological overshoot over 2000–2022. The project builds a data pipeline over dozens of indicator files: cleaning, transforming (including logical reversals of indicators), aggregating world-level trends, and reproducing the paper's summary tables of the social foundation and the ecological ceiling.

**Tools:** pandas, numpy, matplotlib

### [03 — Predicting Human Decisions Under Uncertainty](03-predicting-risky-choice/)
An end-to-end ML project predicting how often people choose a risky gamble, using the choices13k dataset of human decisions. I engineer features from expected-value theory, implement a simplified **BEAST cognitive model** (Best Estimate And Sampling Tools) as a theory-driven baseline, and compare Ridge, Random Forest, and Gradient Boosting with 5-fold cross-validation, randomized hyperparameter search, and permutation importance. The hybrid approach — ML models with the cognitive model's prediction as a feature — outperforms both the pure cognitive model and pure statistical models.

**Tools:** scikit-learn, pandas, numpy, matplotlib

## Data

Each project folder includes the datasets needed to run its notebook end-to-end:

- **01:** `GPT2-large-dimensions.csv` — age/gender mappings of GPT-2 Large's representations for 3,495 social categories, provided with the course materials.
- **02:** Cleaned indicator data (`Soc/` and related folders) from the [supplementary materials](https://www.nature.com/articles/s41586-025-09385-1) of Fanning & Raworth (2025), *Nature*.
- **03:** The public [choices13k dataset](https://github.com/jcpeterson/choices13k) (`c13k_selections.csv`, `c13k_problems.json`) — ~13,000 gamble problems with human choice rates.

Clone the repo and every notebook runs as-is with `Run All` — no extra downloads needed.
## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

## Author

**Sevasti Yfanti** — Software Engineer transitioning into Data/AI Engineering
MSc Artificial Intelligence & Data Science, AUEB (expected March 2027)
[LinkedIn](https://www.linkedin.com/in/sevasti-yfanti/)
