# Socioeconomic and Healthcare Access Indicators in Diabetes Classification

AI SCI 290B Project Proposal | Winter 2027



## 1. Question

Can incorporating socioeconomic and healthcare access indicators improve the classification of self-reported diabetes status compared with a logistic regression baseline using demographic, health, and lifestyle indicators alone, measured by macro-averaged F1-score?



## 2. Motivation

Diabetes is a major public health concern, and socioeconomic circumstances and access to healthcare may be associated with both health outcomes and the likelihood of receiving a diagnosis. This project will examine whether socioeconomic and healthcare access indicators provide additional predictive information beyond demographic, health, and lifestyle indicators. The findings may help public health researchers better understand the usefulness of different types of survey-based health indicators in diabetes classification. Since the dataset represents a single point in time and is self-reported, the results will be interpreted in terms of predictive associations rather than causal relationships or future diabetes risk.



## 3. Data

The [Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset) is publicly available on Kaggle and is derived from the CDC's [2015 Behavioral Risk Factor Surveillance System (BRFSS)](https://www.cdc.gov/brfss/annual_data/annual_2015.html).

The three-class CSV file contains 253,680 observations and 21 predictors, including demographic, physical health, mental health, lifestyle, socioeconomic, and healthcare access indicators. The target variable, `Diabetes_012`, contains three categories: no diabetes (213,703 observations), prediabetes (4,631 observations), and diabetes (35,346 observations).

The dataset was successfully downloaded and loaded. It is approximately 21.6 MB and contains no missing values represented as NaN.



## 4. Machine Learning Task

This project is a multiclass classification task in which each observation represents an individual survey response. The inputs are health-related survey indicators, and the output is the predicted diabetes status category.

Two feature sets will initially be compared:

- **Feature Set A:** 16 demographic, health, and lifestyle indicators.
- **Feature Set B:** All 21 indicators, including education, income, healthcare coverage, cost-related barriers to medical care, and cholesterol check history.



## 5. Approach



## 6. Data Check

The dataset was successfully loaded and examined in `data_check.ipynb`. The preliminary data check confirmed:

- **Dimensions:** 253,680 observations and 21 input features, including all predictors needed for the proposed research question.
- **Missing Values:** No missing values represented as NaN.
- **Target Distribution:** 213,703 no diabetes (84.24%), 4,631 prediabetes (1.83%), and 35,346 diabetes (13.93%) observations, visualized using a bar plot.
- **Identical Rows:** 23,899 (9.42%), which were kept because identical survey responses do not necessarily indicate duplicate respondents.

Despite the class imbalance, the dataset contains a sufficient number of observations in each category for the proposed classification task. Stratified sampling and evaluation metrics that account for all three classes will be important. Overall, the dataset appears computationally manageable and feasible for the proposed 10-week project.



## 7. Risks



## 8. Timeline

