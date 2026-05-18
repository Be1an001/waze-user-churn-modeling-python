# Outputs and Figure Gallery

This folder keeps selected figures used in the public portfolio version of the Waze churn modeling project.

The figures support the README, walkthrough, and final PDF report. They are preserved as review artifacts and should not be read as proof of a deployed system or real business impact.

Local reruns may create separate gitignored files in `artifacts/`, such as saved model objects and metadata.

## Executive Summary

### Executive summary image

![Executive summary](figures/13-waze-executive-summary.png)

File:
- [13-waze-executive-summary.png](figures/13-waze-executive-summary.png)

This image gives a one-page summary of the portfolio rebuild, dataset size, model comparison, and main interpretation.

## Data Quality

### Missing values and raw label distribution

![Missing values and label distribution](figures/01-missing-values-and-label-distribution.png)

File:
- [01-missing-values-and-label-distribution.png](figures/01-missing-values-and-label-distribution.png)

This figure supports the cleaning step. The project drops rows with missing target labels before modeling.

## Exploratory Data Analysis

### Original feature distributions by churn label

![Original feature distributions](figures/02-original-feature-distributions-by-churn.png)

File:
- [02-original-feature-distributions-by-churn.png](figures/02-original-feature-distributions-by-churn.png)

This figure shows the original behavior variables by churn label. It supports the finding that day-level activity and onboarding tenure are important churn-risk signals.

### Engineered feature distributions by churn label

![Engineered feature distributions](figures/03-engineered-feature-distributions-by-churn.png)

File:
- [03-engineered-feature-distributions-by-churn.png](figures/03-engineered-feature-distributions-by-churn.png)

This figure shows selected engineered behavior ratios. It gives more context for the model features but should be interpreted as descriptive, not causal.

### Correlation heatmap

![Correlation heatmap](figures/04-correlation-heatmap.png)

File:
- [04-correlation-heatmap.png](figures/04-correlation-heatmap.png)

The heatmap helps show which numeric variables move together and where feature redundancy may exist.

## Model Comparison

### Validation ROC and Precision-Recall curves

![Validation ROC and PR curves](figures/05-validation-roc-pr-curves.png)

File:
- [05-validation-roc-pr-curves.png](figures/05-validation-roc-pr-curves.png)

This figure supports the validation model comparison. Precision-recall curves are useful because churn is an imbalanced classification task.

### Validation calibration curves

![Validation calibration curves](figures/06-validation-calibration-curves.png)

File:
- [06-validation-calibration-curves.png](figures/06-validation-calibration-curves.png)

This figure supports the calibration review. In this project, Logistic Regression was the cleaner calibrated benchmark.

### CatBoost threshold search

![CatBoost threshold search](figures/07-catboost-threshold-search.png)

File:
- [07-catboost-threshold-search.png](figures/07-catboost-threshold-search.png)

This figure shows the recall-oriented threshold trade-off. Higher recall comes with lower precision, so the tuned threshold should not be described as universally better.

### CatBoost confusion matrices

![CatBoost confusion matrices](figures/08-catboost-confusion-matrices.png)

File:
- [08-catboost-confusion-matrices.png](figures/08-catboost-confusion-matrices.png)

This figure shows how the tuned threshold changes false negatives and false positives on the holdout test set.

## Explainability

### CatBoost feature importances

![CatBoost feature importances](figures/09-catboost-feature-importances.png)

File:
- [09-catboost-feature-importances.png](figures/09-catboost-feature-importances.png)

This figure highlights the strongest CatBoost importance signals, including activity and driving frequency.

### SHAP global importance

![SHAP global importance](figures/10-catboost-shap-global-importance.png)

File:
- [10-catboost-shap-global-importance.png](figures/10-catboost-shap-global-importance.png)

This figure ranks features by average SHAP impact for the trained CatBoost model.

### SHAP summary plot

![SHAP summary](figures/11-catboost-shap-summary.png)

File:
- [11-catboost-shap-summary.png](figures/11-catboost-shap-summary.png)

This figure shows both feature importance and direction for the trained model. SHAP explains model behavior, not causal churn drivers.

### Top SHAP feature: activity_days

![Top SHAP feature](figures/12-catboost-top-shap-activity-days.png)

File:
- [12-catboost-top-shap-activity-days.png](figures/12-catboost-top-shap-activity-days.png)

This figure focuses on `activity_days`, which was the top SHAP feature in the notebook output.
