# Socioeconomic and Healthcare Access Indicators in Diabetes Classification

AI SCI 290B Project Proposal | Winter 2027

## 1. Question

Can incorporating socioeconomic and healthcare access indicators improve the classification of self-reported diabetes status compared with a logistic regression baseline using demographic, health, and lifestyle indicators alone, measured by macro-averaged F1-score?

## 2. Motivation

Socioeconomic circumstances and healthcare access may be associated with both diabetes status and the likelihood of receiving a diagnosis. This project may help public health researchers understand whether socioeconomic and healthcare access indicators provide additional predictive information beyond demographic, health, and lifestyle indicators.

## 3. Data

The [Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset), published by Alex Teboul, is derived from the CDC's [2015 Behavioral Risk Factor Surveillance System (BRFSS)](https://www.cdc.gov/brfss/annual_data/annual_2015.html), also [available on Kaggle](https://www.kaggle.com/datasets/cdc/behavioral-risk-factor-surveillance-system).

The uploader's [data cleaning notebook](https://www.kaggle.com/code/alexteboul/diabetes-health-indicators-dataset-notebook) documents variable selection, numerical recoding, and the exclusion of missing, unknown, or refused responses. Approximately 57.46% of the original 441,456 observations were retained.

The processed dataset contains 253,680 observations, 21 predictors, and three target categories (`Diabetes_012`):

- 0: No diabetes or pregnancy-only diabetes.
- 1: Prediabetes or borderline diabetes.
- 2: Diabetes excluding pregnancy-only diabetes.

**Data access and license:** The approximately 21.6 MB CSV is distributed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) and included in the repository's `data/` directory.

## 4. Machine Learning Task

This is a multiclass classification task in which each observation represents an individual survey response. Two feature sets will be compared to predict reported diabetes status:

- **Feature Set A:** 16 demographic, health, and lifestyle indicators.
- **Feature Set B:** All 21 indicators, adding education, income, healthcare coverage, cost-related barriers to medical care, and cholesterol check history.

## 5. Approach

- **Baseline:** Logistic regression using feature set A, with a majority-class classifier as an additional reference.
- **Models:** Logistic regression and a small neural network (multilayer perceptron) using both feature sets to assess additional predictive value and the usefulness of modeling nonlinear relationships.
- **Data splitting:** A stratified 60/20/20 training, validation, and test split to preserve class proportions. Preprocessing parameters will be determined using training data only.
- **Evaluation:** Macro-averaged F1-score to give equal importance to all classes despite imbalance, supplemented by per-class precision, recall, and confusion matrices.
- **Optional extension:** Examine how training sample size affects relative model performance.

## 6. Data Check

The dataset was successfully loaded in `data_check.ipynb`, confirming 253,680 observations, 21 predictors, no NaN values, and consistent variable coding. The target distribution was visualized: class 0 (84.24%), class 1 (1.83%), and class 2 (13.93%).

The 23,899 identical rows (9.42%) were retained because identical survey responses do not necessarily indicate duplicate respondents. The dataset appears computationally manageable and feasible for the 10-week project.

## 7. Risks

- **Class imbalance:** Prediabetes may be difficult to classify. Class weighting will be considered.
- **Selection bias:** Data cleaning excluded 42.54% of original observations, potentially excluding systematically different respondents.
- **Generalizability:** The data are self-reported, from one point in time, and from 2015. Healthcare access may influence diagnosis. Results cannot establish causality or future diabetes risk.
- **Model complexity:** Neural networks may overfit or provide little improvement over logistic regression.

**Fallback plan:** Simplify to binary classification if necessary. If time or computational constraints arise, prioritize logistic regression and feature set comparisons over neural networks and optional experiments.

## 8. Timeline

| Week | Milestone                                                        |
| ---- | ---------------------------------------------------------------- |
| 1    | Literature review, data quality review, and experimental design. |
| 2    | Data splitting, training-set EDA, and preprocessing.             |
| 3    | Majority-class baseline and logistic regression.                 |
| 4–5  | Neural network development and training.                         |
| 6    | Hyperparameter tuning and class imbalance strategies.            |
| 7    | Validation comparisons and model selection.                      |
| 8    | Final test evaluation, error analysis, and interpretation.       |
| 9    | Optional sample size experiments or remaining issues.            |
| 10   | Documentation, reproducibility, and presentation.                |