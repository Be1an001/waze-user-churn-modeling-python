# Waze User Churn Modeling in Python

This is my portfolio rewrite of the Waze churn case from the Coursera Google Advanced Data Analytics project.

I kept the business question simple: which users look more likely to churn this month, and what signals are most useful for ranking them?  
Then I rebuilt the original learning case into a cleaner public project with stronger model comparison, calibration review, threshold tuning, and SHAP explainability.

## Quick links

- [Portfolio report (PDF)](reports/waze-user-churn-portfolio-report.pdf)
- [Project walkthrough](walkthrough/project-walkthrough.md)
- [Notebook](scripts/01_waze-portfolio-notebook.ipynb)
- [Python script](scripts/02_waze-portfolio-script.py)
- [Data note](data/README.md)
- [Figure gallery](outputs/README.md)

## Project summary

- **Project type:** individual portfolio rebuild
- **Main task:** monthly user churn prediction
- **Raw data:** 14,999 rows, 13 columns
- **Modeling data:** 14,299 labeled users
- **Main tools:** Python, Pandas, scikit-learn, CatBoost, SHAP
- **Main output:** portfolio report + notebook + script + figure set

## Business problem

Waze needs a practical way to flag users at higher churn risk so retention actions can be prioritized better.

This project is not about perfect churn probability estimation.  
It is more about ranking, trade-offs, and model interpretation.

## What I changed in this version

Compared with the original course-style case, I upgraded the workflow by adding:

- stronger model comparison
- a clearer train / validation / test setup
- calibration review
- threshold tuning
- SHAP explainability
- a cleaner GitHub-friendly project structure

## Best results from this version

### Best overall validation model
**Logistic Regression**

Holdout test:
- Accuracy: **0.6738**
- Precision: **0.3135**
- Recall: **0.7061**
- F1: **0.4342**

### Best tree-based validation model
**CatBoost**

Holdout test at default threshold 0.50:
- Accuracy: **0.6752**
- Precision: **0.3096**
- Recall: **0.6765**
- F1: **0.4248**

Holdout test at tuned threshold 0.48:
- Accuracy: **0.6381**
- Precision: **0.2960**
- Recall: **0.7554**
- F1: **0.4253**

## What the model showed

The clearest churn signals were:

- fewer **activity_days**
- fewer **driving_days**
- shorter **onboarding tenure**
- lower **long-term session intensity**

The project also showed that:

- Logistic Regression stayed the better-calibrated benchmark
- CatBoost was useful for nonlinear comparison and SHAP explainability
- threshold tuning improved recall for churn-targeting use cases, but reduced accuracy and precision
- the tuned CatBoost threshold was selected from validation trade-offs, favoring recall while keeping precision at or above 0.30

## Selected visuals

These are selected checked-in portfolio visuals preserved in `outputs/figures/`.

### Executive summary
![Executive summary](outputs/figures/13-waze-executive-summary.png)

### Original behavior patterns
![Original feature distributions](outputs/figures/02-original-feature-distributions-by-churn.png)

### Validation ROC and PR curves
![Validation ROC and PR curves](outputs/figures/05-validation-roc-pr-curves.png)

### Validation calibration
![Validation calibration curves](outputs/figures/06-validation-calibration-curves.png)

### Best tree confusion matrices
![CatBoost confusion matrices](outputs/figures/08-catboost-confusion-matrices.png)

### SHAP summary
![SHAP summary](outputs/figures/11-catboost-shap-summary.png)

## Files in this repo

- [`reports/waze-user-churn-portfolio-report.pdf`](reports/waze-user-churn-portfolio-report.pdf)  
  Final portfolio report PDF

- [`scripts/01_waze-portfolio-notebook.ipynb`](scripts/01_waze-portfolio-notebook.ipynb)  
  Main notebook version and primary rerun path for this repo

- [`scripts/02_waze-portfolio-script.py`](scripts/02_waze-portfolio-script.py)  
  Exported notebook mirror kept as a companion code view

- [`walkthrough/project-walkthrough.md`](walkthrough/project-walkthrough.md)  
  Short guided project tour

- [`outputs/README.md`](outputs/README.md)  
  Figure gallery and output notes

- [`data/README.md`](data/README.md)  
  Dataset note and public data handling note

## Rerun note

If you want to rerun the project, start with the notebook and your own local copy of `waze_dataset.csv`.

Local reruns may also create gitignored files in `artifacts/`, such as saved model objects and a small metadata file.

## Contribution note

This repository is an **individual portfolio rebuild** based on a course-provided learning case and synthetic dataset.

The code, report, figure selection, threshold review, calibration review, and SHAP-focused portfolio presentation in this repo were organized and rebuilt by me for public portfolio use.

## Dataset note

The public repo does **not** include the raw `waze_dataset.csv` file.

This project uses the synthetic Waze dataset provided in the Coursera Google Advanced Data Analytics learning project.  
See the full note here:

- [Dataset note](data/README.md)

## One-line project summary

Portfolio rewrite of the Coursera Google ADA Waze churn case with model comparison, calibration review, threshold tuning, and SHAP explainability.
