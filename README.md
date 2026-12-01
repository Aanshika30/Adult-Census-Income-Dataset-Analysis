Adult Census Income — Responsible AI Stress Tests
Purpose: Reproducibly compare OLS and logistic regression, investigate subgroup effects, test omitted-variable bias, inspect confident errors, and evaluate fairness metrics.

Dataset: UCI Adult / Census Income. This notebook combines the official adult.data and adult.test files, normalizes their target labels, and then creates one stratified 70/30 train/test split (RANDOM_STATE = 15) so every model uses the same split.
