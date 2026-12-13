# Gold Recovery Prediction

## Problem
Predict gold recovery at the rougher and final stages of an ore purification process, to help optimize production.

## Data
Process measurements indexed by date and time (train, test and full datasets).

## Approach
1. Validation of the recovery formula and analysis of metal concentrations by stage.
2. Removal of erroneous measurements and comparison of feed distributions between train and test.
3. Model selection with time-series cross-validation (5 folds) against a constant baseline.

## Results

| Metric | Value |
|---|---|
| Model | Regularized Random Forest |
| Final weighted sMAPE (test) | 7.11 |
| Baseline sMAPE | 7.25 |

The improvement over the baseline is modest and is reported as such.

## Notebook
[`gold_recovery_prediction.ipynb`](gold_recovery_prediction.ipynb)

## How to run
The notebook loads its data directly from [ZarRomM/Datasets](https://github.com/ZarRomM/Datasets), so it runs as is:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn lightgbm catboost statsmodels
jupyter notebook gold_recovery_prediction.ipynb
```

## Tech stack
Python · pandas · scikit-learn

---
Author: **Mauricio Zárate Romero** · [LinkedIn](https://www.linkedin.com/in/mzarom) · [GitHub](https://github.com/ZarRomM)
