# Socioeconomic and Healthcare Access Indicators in Diabetes Classification

AI SCI 290B Project Proposal | Winter 2027



## 1. Question

Can incorporating socioeconomic and healthcare access indicators improve the classification of self-reported diabetes status compared with a logistic regression baseline using demographic, health, and lifestyle indicators alone, measured by macro-averaged F1-score?



## 2. Motivation

Diabetes is a major public health concern, and socioeconomic circumstances and access to healthcare may be associated with both health outcomes and the likelihood of receiving a diagnosis. This project will examine whether socioeconomic and healthcare access indicators provide additional predictive information beyond demographic, health, and lifestyle indicators. The findings may help public health researchers better understand the usefulness of different types of survey-based health indicators in diabetes classification. Since the dataset represents a single point in time and is self-reported, the results will be interpreted in terms of predictive associations rather than causal relationships or future diabetes risk.



## 3. Data

The [Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset), published by Alex Teboul on Kaggle, is a processed version of the CDC's [2015 Behavioral Risk Factor Surveillance System (BRFSS)](https://www.cdc.gov/brfss/annual_data/annual_2015.html). The original survey dataset is also [available on Kaggle](https://www.kaggle.com/datasets/cdc/behavioral-risk-factor-surveillance-system). The dataset preparation and cleaning procedures are documented in the uploader's [data cleaning notebook](https://www.kaggle.com/code/alexteboul/diabetes-health-indicators-dataset-notebook).

The original dataset contained 441,456 survey responses and 330 variables. During the uploader's data preparation process, relevant variables were selected, observations with missing, unknown, or refused responses were removed, and variables were recoded into numerical formats. Approximately 57.46% of the original observations were retained.

The three-class CSV file contains 253,680 observations and 21 predictors, including demographic, physical health, mental health, lifestyle, socioeconomic, and healthcare access indicators. The target variable, `Diabetes_012`, contains three categories: no diabetes or diabetes only during pregnancy (213,703 observations), prediabetes or borderline diabetes (4,631 observations), and diabetes excluding pregnancy-only diabetes (35,346 observations).

The dataset was successfully downloaded and loaded. It is approximately 21.6 MB and contains no missing values represented as NaN.

**Data access and license:** The dataset is distributed under [CC0 1.0 Universal (Public Domain)](https://creativecommons.org/publicdomain/zero/1.0/). The three-class CSV file is included in the repository's `data/` directory. The data check can be reproduced by running `data_check.ipynb` from the repository root.



## 4. Machine Learning Task

This project is a multiclass classification task in which each observation represents an individual survey response. The inputs are health-related survey indicators, and the output is the predicted diabetes status category.

Two feature sets will initially be compared:

- **Feature Set A:** 16 demographic, health, and lifestyle indicators.
- **Feature Set B:** All 21 indicators, including education, income, healthcare coverage, cost-related barriers to medical care, and cholesterol check history.



## 5. Approach

- **Baseline:** Logistic regression using the 16 predictors in feature set A. A majority-class classifier will also serve as a simple performance reference.
- **Models:** Logistic regression and a small neural network (multilayer perceptron) will each be trained using feature sets A and B to evaluate the additional predictive value of socioeconomic and healthcare access indicators. Comparing the two model types will also help assess whether modeling nonlinear relationships and interactions improves classification performance.
- **Data splitting:** A stratified 60/20/20 training, validation, and test split will preserve class proportions, particularly for the underrepresented prediabetes category. Preprocessing parameters will be determined using only the training data, and the test set will be reserved for final evaluation.
- **Evaluation:** Macro-averaged F1-score will be the primary metric because it gives equal importance to each target class despite class imbalance. Per-class precision, recall, and confusion matrices will provide additional insight into model performance.
- **Optional extension:** If time permits, the effect of training sample size on the relative performance of logistic regression and neural networks will also be investigated.



## 6. Data Check

The dataset was successfully loaded and examined in `data_check.ipynb`. The preliminary data check confirmed:

- **Dimensions:** 253,680 observations and 21 input features, including all predictors needed for the proposed research question.
- **Missing Values:** No missing values represented as NaN.
- **Target Distribution:** 213,703 no diabetes or pregnancy-only diabetes (84.24%), 4,631 prediabetes or borderline diabetes (1.83%), and 35,346 diabetes excluding pregnancy-only diabetes (13.93%) observations, visualized using a bar plot.
- **Identical Rows:** 23,899 (9.42%), which were kept because identical survey responses do not necessarily indicate duplicate respondents.
- **Variable Coding:** Observed values are consistent with the expected coding of all 22 variables. No unexpected category codes were identified.

Despite the class imbalance, the dataset contains a sufficient number of observations in each category for the proposed classification task. Stratified sampling and evaluation metrics that account for all three classes will be important. Overall, the dataset appears computationally manageable and feasible for the proposed 10-week project.



## 7. Risks

- **Class imbalance:** Prediabetes accounts for only 1.83% of observations, which may make this category difficult to classify. Class weighting and per-class evaluation will be considered.
- **Data quality and selection bias:** The dataset is based on self-reported survey responses. Approximately 42.54% of the original observations were excluded during data cleaning. Respondents with incomplete, unknown, or refused responses may differ systematically from those retained, potentially introducing selection bias.
- **Limited generalizability:** The data are cross-sectional and were collected in 2015. Healthcare access may also influence the likelihood of receiving a diabetes diagnosis. Therefore, the results cannot establish causal relationships or predict future diabetes risk.
- **Model complexity:** Neural networks may overfit or provide little improvement over logistic regression.

**Fallback plan:** If multiclass classification proves too challenging, the project will be simplified to binary classification of reported diabetes status. If time or computational constraints arise, the analysis will prioritize logistic regression and the comparison of feature sets A and B, omitting optional experiments.



## 8. Timeline

| Week | Milestone |
|---|---|
| 1 | Review relevant scientific literature, verify data quality and finalize the experimental design. |
| 2 | Split the dataset, conduct training-set exploratory data analysis, and develop preprocessing procedures. |
| 3 | Implement the majority-class baseline and logistic regression models. |
| 4-5 | Develop and train neural networks using both feature sets. |
| 6 | Tune hyperparameters and investigate methods for addressing class imbalance. |
| 7 | Compare validation performance across feature sets and model types, and finalize model selection. |
| 8 | Conduct final test-set evaluation, per-class error analysis, and scientific interpretation. |
| 9 | Conduct optional training sample size experiments if time permits, or address remaining issues. |
| 10 | Finalize documentation, verify reproducibility, and prepare the final project presentation. |
