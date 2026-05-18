# Waze User Churn Project Walkthrough

This walkthrough gives a short guided view of the Waze churn modeling portfolio project. The main goal is to make the analysis easy to follow without reading every notebook cell first.

## Business Problem

The project asks:

**Which users look more likely to churn this month, and what signals are most useful for ranking them?**

I treated this as a churn-risk ranking problem. For a retention use case, missing real churn users can be costly, but flagging too many users also creates outreach cost. Because of that, the project focuses on recall, precision, calibration, and threshold trade-offs rather than accuracy alone.

This is not a production Waze churn system. It is an educational portfolio rebuild using a synthetic course dataset.

## Dataset and Scope

This project uses the synthetic Waze dataset from the Coursera Google Advanced Data Analytics learning project.

- Raw data: **14,999 rows**
- Raw columns: **13**
- Missing target labels: **700**
- Modeling data after dropping missing target rows: **14,299 labeled users**
- Final modeling features: **28 predictors**
- Positive class: churned users

The public repo does not include the raw CSV. The data note explains the expected filename and source context:

- [Data README](../data/README.md)

## Workflow

The main workflow was:

```text
load -> quality check -> feature engineering -> split -> compare models -> calibration -> threshold tuning -> SHAP -> summary
```

I kept the PACE idea from the course project, but rebuilt the workflow into a cleaner portfolio version with broader model comparison and clearer trade-off discussion.

## Analysis Materials

- [Portfolio report PDF](../reports/waze-user-churn-portfolio-report.pdf)
- [Main notebook](../scripts/01_waze-portfolio-notebook.ipynb)
- [Exported Python script](../scripts/02_waze-portfolio-script.py)
- [Figure gallery](../outputs/README.md)

The notebook is the main review and rerun artifact. The Python script is an exported companion view of the same workflow.

## Data Loading

The notebook supports Colab upload and local fallback to `waze_dataset.csv`.

```python
try:
    from google.colab import files
    uploaded = files.upload()
    file_name = next(iter(uploaded))
    df0 = pd.read_csv(io.BytesIO(uploaded[file_name]))
except Exception:
    file_name = "waze_dataset.csv"
    df0 = pd.read_csv(file_name)
```

For local reruns, the CSV needs to be placed in the repository root. The CSV is not committed to this repo.

## Data Quality

The first checks focused on structure, missing values, and duplicate rows.

![Missing values and label distribution](../outputs/figures/01-missing-values-and-label-distribution.png)

Confirmed cleaning findings:

- only `label` had missing values
- there were **700 missing target rows**
- duplicate rows reported: **0**
- rows with missing target labels were dropped before modeling

## Feature Engineering and EDA

The analysis created behavior-based features such as:

- favorite navigation totals
- kilometers per driving day
- percent of sessions in the last month
- total sessions per day
- drives per session
- minutes per drive
- driving days per activity day
- nondriving activity days

The clearest churn story came from day-level behavior frequency.

### Original behavior features

![Original feature distributions](../outputs/figures/02-original-feature-distributions-by-churn.png)

### Engineered behavior features

![Engineered feature distributions](../outputs/figures/03-engineered-feature-distributions-by-churn.png)

Main EDA reading:

- users who churn were active on fewer days
- users who churn also drove on fewer days
- longer onboarding tenure was associated with lower churn risk
- day-level engagement was more useful to explain than raw distance alone

These patterns should be read as predictive signals, not causal proof.

## Correlation Check

The correlation heatmap helped show how numeric features moved together.

![Correlation heatmap](../outputs/figures/04-correlation-heatmap.png)

This helped keep the feature story cleaner before the modeling section.

## Model Comparison

I compared five models:

- Logistic Regression
- Random Forest
- XGBoost
- LightGBM
- CatBoost

### Validation ROC and Precision-Recall curves

![Validation ROC and PR](../outputs/figures/05-validation-roc-pr-curves.png)

### Calibration check

![Validation calibration curves](../outputs/figures/06-validation-calibration-curves.png)

Main model-selection result:

- Logistic Regression was the best overall validation model.
- CatBoost was the best tree-based validation model.
- Logistic Regression was the cleaner calibrated benchmark.
- CatBoost was useful for nonlinear comparison and SHAP interpretation.

## Threshold Tuning

I tuned the CatBoost threshold because the retention use case cared about catching more churned users.

The selected threshold came from validation trade-offs, with a goal of improving recall while keeping validation precision at or above 0.30.

![Threshold search](../outputs/figures/07-catboost-threshold-search.png)

This improved recall, but it reduced accuracy and precision. That trade-off matters because low precision means more false positives in a retention campaign.

## Holdout Test Results

### CatBoost confusion matrices

![CatBoost confusion matrices](../outputs/figures/08-catboost-confusion-matrices.png)

Holdout test results:

| Model setup | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic Regression at 0.50 | 0.6738 | 0.3135 | 0.7061 | 0.4342 |
| CatBoost at 0.50 | 0.6752 | 0.3096 | 0.6765 | 0.4248 |
| CatBoost at 0.48 | 0.6381 | 0.2960 | 0.7554 | 0.4253 |

The tuned CatBoost threshold should be interpreted as a recall-oriented targeting option, not as a universally better model.

## Explainability

### CatBoost feature importance

![CatBoost feature importances](../outputs/figures/09-catboost-feature-importances.png)

### SHAP global importance

![SHAP global importance](../outputs/figures/10-catboost-shap-global-importance.png)

### SHAP summary

![SHAP summary](../outputs/figures/11-catboost-shap-summary.png)

### Top SHAP feature

![Top SHAP feature](../outputs/figures/12-catboost-top-shap-activity-days.png)

Main interpretation:

- fewer `activity_days` pushed predictions closer to churn
- fewer `driving_days` also pushed predictions closer to churn
- shorter onboarding tenure mattered in the trained model
- the SHAP story matched the EDA story at a behavior-theme level

SHAP explains how the trained model used features. It does not prove that changing one feature would cause churn to change.

## Main Takeaways

- Lower day-level engagement was the clearest churn-risk signal.
- Calibration mattered because model scores could be used for ranking or campaign rules.
- Logistic Regression was the cleaner overall benchmark.
- CatBoost was useful for tree-based explanation and threshold tuning.
- Threshold tuning improved recall but increased the false-positive trade-off.

## My Role / Contribution

This repository is an individual portfolio rebuild based on a course-provided learning case and synthetic dataset.

I rebuilt:

- the notebook structure
- the exported Python script view
- the model comparison framing
- the calibration and threshold review
- the SHAP explanation section
- the portfolio report and figure gallery

## Limitations

- The dataset is synthetic and course-provided.
- The raw CSV is not included in the public repo.
- This is not real Waze work and does not confirm real stakeholder use.
- The model is for churn-risk ranking support, not automated retention decisions.
- Low precision means many flagged users may not actually churn.
- SHAP and feature importance are predictive explanations, not causal evidence.
- No SQL, dashboard, Streamlit app, GenAI component, or production MLOps workflow is included.
- Reruns depend on access to the external course CSV and compatible package versions.

## Related Files

- [Project README](../README.md)
- [Portfolio report PDF](../reports/waze-user-churn-portfolio-report.pdf)
- [Main notebook](../scripts/01_waze-portfolio-notebook.ipynb)
- [Exported Python script](../scripts/02_waze-portfolio-script.py)
- [Scripts README](../scripts/README.md)
- [Data README](../data/README.md)
- [Outputs and figure gallery](../outputs/README.md)
