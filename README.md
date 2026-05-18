# Waze User Churn Modeling in Python

## Short Summary

This project is an individual Python portfolio rebuild of the Waze churn case from the Coursera Google Advanced Data Analytics project.

The goal was to use a synthetic user-level dataset to rank users by churn risk and explain which usage patterns were most useful for that ranking. This is best understood as a churn-risk decision-support project, not a production Waze system or an automated retention tool.

## Project Type / Status / Tools

- **Project type:** applied machine learning decision-support project
- **Secondary focus:** exploratory data analysis and portfolio reporting
- **Status:** portfolio notebook and report; reproducible only if the reader has access to the course CSV
- **Dataset:** synthetic Waze user behavior data from a course-provided learning case
- **Main tools:** Python, Pandas, NumPy, scikit-learn, XGBoost, LightGBM, CatBoost, SHAP, Matplotlib, Seaborn, Jupyter / Colab
- **Main outputs:** notebook, exported script, portfolio report, walkthrough, and checked-in figure gallery

## Business Problem

User churn prediction can help a retention or product team decide which users may need follow-up. In this project, the business question was:

**Which users look more likely to churn this month, and which behavior signals are most useful for ranking them?**

The analysis focuses on ranking and review. It does not claim to make final automated decisions about users, and it does not represent real Waze deployment or measured business impact.

## Project Objective

The objective was to rebuild the original learning case into a clearer portfolio project by:

- checking data quality and missing target labels
- engineering churn-related behavior features
- comparing several classification models
- reviewing calibration, not only accuracy
- tuning a CatBoost threshold for a recall-oriented churn-targeting scenario
- using feature importance and SHAP to explain the trained model
- summarizing the trade-offs in a GitHub-readable format

## Dataset and Scope

The public repository does not include the raw `waze_dataset.csv` file. The dataset comes from a course-provided synthetic Waze learning case, and I kept the CSV out of the repo because redistribution rights are not clearly confirmed.

Confirmed project scope:

- Raw data: **14,999 rows** and **13 columns**
- Missing target labels: **700 rows**
- Modeling data after dropping missing target rows: **14,299 labeled users**
- Final modeling features: **28 predictors**
- Target: `label`, encoded as `label2`, where churned users are treated as the positive class
- Split design: stratified train / validation / test split
- Train size: **8,579 rows**
- Validation size: **2,860 rows**
- Test size: **2,860 rows**
- Churn rate across splits: about **17.7%**

The raw columns are documented in [data/README.md](data/README.md).

## My Role / Contribution

This was an individual portfolio rebuild based on a course-provided synthetic dataset and case prompt.

I rebuilt the workflow in Python, organized the notebook and exported script, added broader model comparison, reviewed calibration, tuned a decision threshold, created SHAP-based interpretation, and prepared the report and figure gallery for public portfolio review.

## Methodology

The main workflow was:

1. Load the course CSV through Colab upload or local fallback.
2. Check row counts, column types, missing values, label distribution, and duplicate rows.
3. Drop rows with missing target labels.
4. Encode the target and device field.
5. Engineer behavior features using safe division to avoid divide-by-zero issues.
6. Create a stratified train / validation / test split.
7. Clip extreme feature values using training-set quantiles.
8. Compare Logistic Regression, Random Forest, XGBoost, LightGBM, and CatBoost.
9. Evaluate models with accuracy, precision, recall, F1, F2, balanced accuracy, MCC, ROC-AUC, PR-AUC, and Brier score.
10. Review calibration for the strongest baseline and tree-based model.
11. Tune the CatBoost threshold using validation trade-offs.
12. Explain CatBoost behavior with feature importance and SHAP.

## Key Findings

- The only missing values were in the target label, with **700 missing target rows**.
- Logistic Regression was the best overall validation model in this portfolio rebuild.
- CatBoost was the best tree-based validation model and was useful for nonlinear comparison and SHAP interpretation.
- The tuned CatBoost threshold improved recall but reduced precision and accuracy, so it should be read as a retention-prioritization trade-off.
- Important churn-risk signals included fewer `activity_days`, fewer `driving_days`, shorter onboarding tenure, and weaker long-term usage intensity.
- SHAP helped explain how the trained model used features, but it should not be interpreted as causal proof that these features cause churn.

## Model Evaluation Note

The project keeps two model views separate:

- **Logistic Regression** as the best overall validation benchmark
- **CatBoost** as the best tree-based model for nonlinear comparison and explanation

Holdout test results:

| Model setup | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic Regression at 0.50 | 0.6738 | 0.3135 | 0.7061 | 0.4342 |
| CatBoost at 0.50 | 0.6752 | 0.3096 | 0.6765 | 0.4248 |
| CatBoost at 0.48 | 0.6381 | 0.2960 | 0.7554 | 0.4253 |

The tuned CatBoost threshold caught more churned users, but precision fell below the validation target level on the holdout test set. In a real retention campaign, that would mean more false positives and higher outreach cost.

## Visual Highlights

Selected visuals are preserved in [outputs/figures](outputs/figures).

### Executive summary

![Executive summary](outputs/figures/13-waze-executive-summary.png)

### Original behavior patterns

![Original feature distributions](outputs/figures/02-original-feature-distributions-by-churn.png)

The original feature distributions show that activity frequency and onboarding tenure are easier to explain than raw distance alone.

### Validation ROC and Precision-Recall curves

![Validation ROC and PR curves](outputs/figures/05-validation-roc-pr-curves.png)

This chart supports the model comparison and shows why PR-focused metrics matter for an imbalanced churn task.

### Validation calibration

![Validation calibration curves](outputs/figures/06-validation-calibration-curves.png)

Calibration matters because a churn model may be used for ranking or campaign rules. In this project, Logistic Regression was the cleaner calibrated benchmark.

### CatBoost threshold trade-off

![CatBoost threshold search](outputs/figures/07-catboost-threshold-search.png)

The threshold search shows a recall-oriented trade-off: higher recall comes with lower precision.

### CatBoost confusion matrices

![CatBoost confusion matrices](outputs/figures/08-catboost-confusion-matrices.png)

The confusion matrices show how the tuned threshold changes false negatives and false positives.

### SHAP summary

![SHAP summary](outputs/figures/11-catboost-shap-summary.png)

SHAP helps explain the trained CatBoost model's behavior. It is a predictive explanation, not causal evidence.

## Repository Structure

```text
waze-user-churn-modeling-python/
+-- README.md
+-- data/
|   +-- README.md
+-- outputs/
|   +-- README.md
|   +-- figures/
+-- reports/
|   +-- waze-user-churn-portfolio-report.pdf
+-- scripts/
|   +-- README.md
|   +-- 01_waze-portfolio-notebook.ipynb
|   +-- 02_waze-portfolio-script.py
+-- walkthrough/
|   +-- project-walkthrough.md
+-- requirements.txt
```

## How to Review This Project

The easiest review path is:

1. Read this README for the project framing and main findings.
2. Open [walkthrough/project-walkthrough.md](walkthrough/project-walkthrough.md) for a guided project tour.
3. Review the final report at [reports/waze-user-churn-portfolio-report.pdf](reports/waze-user-churn-portfolio-report.pdf).
4. Inspect the main notebook at [scripts/01_waze-portfolio-notebook.ipynb](scripts/01_waze-portfolio-notebook.ipynb).
5. Use [scripts/02_waze-portfolio-script.py](scripts/02_waze-portfolio-script.py) as a readable exported code view.
6. Review the figure gallery in [outputs/README.md](outputs/README.md).

## Reproducibility Notes

The notebook supports two data-loading paths:

- Colab upload
- local fallback to a file named `waze_dataset.csv`

To rerun the analysis locally, place your own course-provided copy of `waze_dataset.csv` in the repository root. The public repo does not include the CSV.

The dependency list is in [requirements.txt](requirements.txt), but package versions are not pinned. Local reruns may also create gitignored files in `artifacts/`, such as saved model objects and metadata.

## Limitations

- The dataset is synthetic and course-provided.
- The raw CSV is not included in the public repository.
- This is not real Waze work and does not confirm real stakeholder use.
- The project is not a production churn system or deployed app.
- The model is better understood as churn-risk ranking support, not an automated user-targeting decision system.
- Low precision means many users flagged as churn risks may not actually churn.
- SHAP and feature importance describe model behavior, not causal drivers of churn.
- No SQL, dashboard, Streamlit, GenAI, or full MLOps component is included.
- Reproducibility depends on access to the external course CSV and compatible package versions.

## Future Improvements

- Add a simple retention-cost scenario to make the threshold trade-off more concrete.
- Add cross-validation or repeated splits for more stable model comparison.
- Add segment-level error analysis to see where false positives and false negatives occur.
- Pin package versions for cleaner reproducibility.
- Add a small model card that documents intended use, limitations, and non-causal interpretation.
- If the raw data license allows it, add a small sample or schema-only test file for easier local checks.

## Related Files

- [Project walkthrough](walkthrough/project-walkthrough.md)
- [Portfolio report PDF](reports/waze-user-churn-portfolio-report.pdf)
- [Main notebook](scripts/01_waze-portfolio-notebook.ipynb)
- [Exported Python script](scripts/02_waze-portfolio-script.py)
- [Scripts README](scripts/README.md)
- [Data README](data/README.md)
- [Outputs and figure gallery](outputs/README.md)
- [Output figures](outputs/figures)
- [Requirements file](requirements.txt)
