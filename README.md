# Bank Marketing Campaign Response Prediction

## Project Overview

This project uses Machine Learning to predict whether a customer will subscribe to a bank's term deposit after being contacted through a marketing campaign.

The project uses the **Bank Marketing Dataset from the UCI Machine Learning Repository** and compares four classification algorithms:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

The goal is to identify potential customers who are more likely to subscribe, helping banks make their marketing campaigns more effective.

## Problem Statement

Bank marketing campaigns involve contacting many customers, but only a small percentage actually subscribe to term deposits.

This project aims to build a classification model that predicts customer subscription (`yes` or `no`) using customer information and previous campaign details.

## Project Objective

- Analyse customer and campaign data.
- Perform data preprocessing and feature engineering.
- Train and compare multiple classification models.
- Evaluate models using appropriate classification metrics.
- Select a suitable final model for predicting potential subscribers.
## Dataset

- **Source:** UCI Machine Learning Repository – Bank Marketing Dataset
- **File:** `bank-full.csv`
- **Total records:** 45,211
- **Total columns:** 17
- **Target variable:** `y` (yes/no)

The dataset contains customer details, financial information and previous marketing campaign information.

### Target Distribution

- No subscription: 88.30%
- Subscription: 11.70%

The dataset is imbalanced because significantly fewer customers subscribed to the term deposit.

## Data Preprocessing

The following preprocessing steps were performed:

1. Checked for missing values and duplicate records.
2. Converted the target variable into numerical values:
   - `no` → 0
   - `yes` → 1
3. Separated numerical and categorical features.
4. Applied `StandardScaler` to numerical features.
5. Applied `OneHotEncoder` to categorical features.
6. Used an 80:20 stratified train-test split to preserve the target distribution.

### Handling Data Leakage

The `duration` feature was excluded from model training because it represents the duration of the marketing call.

Since this information is only available after the call, using it would cause data leakage and would not reflect a real-world prediction scenario.

The `pdays` value of `-1` was retained because it indicates that the customer was not previously contacted during an earlier campaign.
## Models Implemented

Four classification algorithms were trained and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. XGBoost Classifier

All models were trained using preprocessing pipelines to ensure consistent data transformation.

## Model Evaluation

The models were evaluated using:

- **Accuracy:** Overall percentage of correct predictions.
- **Precision:** How many predicted subscribers actually subscribed.
- **Recall:** How many actual subscribers were correctly identified.
- **F1-Score:** Balance between precision and recall.
- **ROC-AUC:** Ability to distinguish between subscribers and non-subscribers across different thresholds.
- **PR-AUC:** Performance focused on identifying the minority positive class.

### Model Comparison (Default Threshold = 0.5)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 75.48% | 26.62% | 62.38% | 37.32% | 0.7722 | 0.4093 |
| Decision Tree | 84.01% | 30.83% | 29.49% | 30.14% | 0.6036 | 0.1734 |
| Random Forest | 88.07% | 48.83% | 41.30% | 44.75% | 0.7913 | 0.4292 |
| XGBoost | 89.62% | 65.87% | 23.35% | 34.47% | 0.8095 | 0.4753 |

XGBoost achieved the highest ROC-AUC and PR-AUC scores among the four models.

## Feature Importance

Random Forest feature importance was analysed to understand which features contributed most to the model's predictions.

The top features included:

- Balance
- Age
- Day of the month
- Number of campaign contacts
- Previous contact information
- Previous campaign outcome

Feature importance indicates predictive usefulness, not a causal relationship.
## Threshold Tuning

Since the dataset is imbalanced, the default classification threshold of 0.5 may not provide the best balance between precision and recall.

The XGBoost model's classification threshold was tuned using validation data.

- Default threshold: 0.5
- Selected threshold: 0.2
- Validation F1-score at 0.2: 50.54%

A lower threshold helps the model identify more potential subscribers, although it may also increase false-positive predictions.

## Final Model Performance

The selected XGBoost model was retrained on the complete training dataset and evaluated on the untouched test dataset using the selected threshold of 0.2.

| Metric | Test Result |
|---|---:|
| Threshold | 0.2 |
| Precision | 47.50% |
| Recall | 52.93% |
| F1-Score | 50.07% |

## Conclusion

This project demonstrates how machine learning can help predict customer responses to bank marketing campaigns.

Among the four models, XGBoost achieved the highest ROC-AUC and PR-AUC scores. Threshold tuning improved its balance between precision and recall.

The final model provides a useful starting point for identifying potential term-deposit subscribers. Further improvements could include hyperparameter tuning, cross-validation and model explainability techniques.