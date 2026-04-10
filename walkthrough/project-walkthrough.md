# Waze User Churn Project Walkthrough

This is the short walkthrough version of my Waze churn portfolio project.

If someone opens this repo and does not want to read the full notebook first, this file should make the project easier to follow.

## Main project files

- [Portfolio report PDF](../reports/waze-user-churn-portfolio-report.pdf)
- [Notebook](../scripts/01_waze-portfolio-notebook.ipynb)
- [Python script](../scripts/02_waze-portfolio-script.py)
- [Data note](../data/README.md)
- [Figure gallery](../outputs/README.md)

## 1. Business problem

The business question was simple:

**Which users look more likely to churn this month, and what signals are most useful for ranking them?**

I treated this as a **churn-risk ranking** task, not a perfect probability estimation task.

That means I cared more about:
- recall
- F1 / F2
- practical ranking quality
- model explainability

## 2. Dataset

This project uses the synthetic Waze dataset from the Coursera Google Advanced Data Analytics learning project.

- raw data: **14,999 rows**
- raw columns: **13**
- missing target labels: **700**
- final modeling data: **14,299 labeled users**

The public repo does not include the raw CSV.

See the full note here:

- [Data note](../data/README.md)

## 3. Workflow

My main workflow was:

**load -> quality check -> feature engineering -> split -> compare models -> calibration -> threshold tuning -> SHAP -> summary**

I kept the Google PACE idea, but I rebuilt the project in a more portfolio-friendly format.

## 4. Code setup

The notebook is the main rerun path in this repo.

It supports Colab upload and local fallback to `waze_dataset.csv`.

For the local fallback, place `waze_dataset.csv` in the repo root so it can be read as `waze_dataset.csv`.

Selected code from the project:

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

Main files:
- [Notebook](../scripts/01_waze-portfolio-notebook.ipynb)
- [Script](../scripts/02_waze-portfolio-script.py) companion mirror exported from the notebook workflow

## 5. Data quality check

I started with missing-value and label checks.

![Missing values and label distribution](../outputs/figures/01-missing-values-and-label-distribution.png)

What I found:
- only `label` had missing values
- there were **700 missing target rows**
- I dropped those rows before modeling

## 6. EDA

The clearest churn story came from simple behavior frequency.

### Original behavior features
![Original feature distributions](../outputs/figures/02-original-feature-distributions-by-churn.png)

### Engineered behavior features
![Engineered feature distributions](../outputs/figures/03-engineered-feature-distributions-by-churn.png)

Main EDA read:
- users who churn are active on fewer days
- users who churn also drive on fewer days
- longer onboarding tenure is linked to lower churn risk
- day-level engagement is more useful than raw trip distance alone

## 7. Correlation check

I used a correlation heatmap to see which numeric features moved together.

![Correlation heatmap](../outputs/figures/04-correlation-heatmap.png)

This helped me keep the feature story cleaner before the modeling section.

## 8. Model comparison

I compared:
- Logistic Regression
- Random Forest
- XGBoost
- LightGBM
- CatBoost

### Validation ROC and Precision-Recall curves
![Validation ROC and PR](../outputs/figures/05-validation-roc-pr-curves.png)

### Calibration check
![Validation calibration curves](../outputs/figures/06-validation-calibration-curves.png)

Main result:
- **Logistic Regression** was the best overall validation model
- **CatBoost** was the best tree-based validation model
- Logistic Regression probabilities were better calibrated
- CatBoost was more useful for nonlinear comparison and SHAP

## 9. Threshold tuning

I tuned the CatBoost threshold because the project use case cared about recall for churn targeting.

I selected that threshold from validation trade-offs, favoring stronger recall while keeping precision at or above 0.30.

![Threshold search](../outputs/figures/07-catboost-threshold-search.png)

This improved recall, but reduced accuracy and precision.

## 10. Best tree model test view

### CatBoost confusion matrices
![CatBoost confusion matrices](../outputs/figures/08-catboost-confusion-matrices.png)

On the holdout test set:

### Best overall benchmark: Logistic Regression @ 0.50
- Accuracy: **0.6738**
- Precision: **0.3135**
- Recall: **0.7061**
- F1: **0.4342**

### Best tree model: CatBoost @ 0.50
- Accuracy: **0.6752**
- Precision: **0.3096**
- Recall: **0.6765**
- F1: **0.4248**

### Tuned CatBoost @ 0.48
- Accuracy: **0.6381**
- Precision: **0.2960**
- Recall: **0.7554**
- F1: **0.4253**

## 11. Explainability

### Feature importance
![CatBoost feature importances](../outputs/figures/09-catboost-feature-importances.png)

### SHAP global importance
![SHAP global importance](../outputs/figures/10-catboost-shap-global-importance.png)

### SHAP summary
![SHAP summary](../outputs/figures/11-catboost-shap-summary.png)

### Top SHAP feature
![Top SHAP feature](../outputs/figures/12-catboost-top-shap-activity-days.png)

Main explanation:
- fewer `activity_days` pushed predictions closer to churn
- fewer `driving_days` also pushed predictions closer to churn
- shorter onboarding tenure mattered too
- the SHAP story matched the EDA story

## 12. Main takeaways

My main takeaways from this rebuild were:

- lower day-level engagement is the clearest churn signal
- calibration matters, not just recall
- Logistic Regression stayed the cleaner overall benchmark
- CatBoost was the better tree-based explainability example
- threshold tuning is useful when the business use case values recall more than raw accuracy

## 13. Contribution note

This repo is an **individual portfolio rebuild** based on a course-provided learning case and synthetic dataset.

I personally rebuilt:
- the notebook structure
- the Python script version
- the model comparison framing
- the calibration and threshold review
- the SHAP visuals
- the portfolio report and GitHub project presentation

## 14. Final report and executive summary

- [Portfolio report PDF](../reports/waze-user-churn-portfolio-report.pdf)
- [Executive summary image](../outputs/figures/13-waze-executive-summary.png)

The checked-in figures in `outputs/figures/` are preserved portfolio visuals for this public repo.

![Executive summary](../outputs/figures/13-waze-executive-summary.png)

## 15. Conclusion

This project is best treated as a **portfolio-friendly churn ranking project**.

It shows:
- data cleaning
- feature engineering
- model comparison
- calibration review
- threshold tuning
- SHAP explainability

For business use, I would treat the final model as a ranking and targeting tool, not a fully automated churn decision engine.

Local reruns may also create gitignored files in `artifacts/`, such as saved model objects and a small metadata file.
