# Scripts

This folder contains the main analysis files for the Waze churn modeling portfolio project.

## Files

- [01_waze-portfolio-notebook.ipynb](01_waze-portfolio-notebook.ipynb)  
  Main notebook version and primary review path. It contains the step-by-step workflow and executed outputs.

- [02_waze-portfolio-script.py](02_waze-portfolio-script.py)  
  Exported Python script mirror of the notebook workflow. It is useful as a readable code view, but the notebook is the main artifact.

## Recommended Review Order

For a quick project review, start with:

1. [Project README](../README.md)
2. [Project walkthrough](../walkthrough/project-walkthrough.md)
3. [Portfolio report PDF](../reports/waze-user-churn-portfolio-report.pdf)
4. [Notebook](01_waze-portfolio-notebook.ipynb)
5. [Python script](02_waze-portfolio-script.py)

## What the Notebook Covers

The notebook covers:

- data loading from Colab upload or local CSV fallback
- missing-value, duplicate, and label checks
- dropping rows with missing target labels
- churn-related feature engineering
- stratified train / validation / test split
- Logistic Regression, Random Forest, XGBoost, LightGBM, and CatBoost comparison
- calibration review
- CatBoost threshold tuning
- CatBoost feature importance and SHAP explanation
- local artifact export on rerun

## Data Loading Note

The project expects a file named `waze_dataset.csv`.

The raw CSV is not included in this repository. To rerun the notebook, use your own course-provided copy of the dataset and place it in the repository root, or upload it through Colab when prompted.

See the full data note here:

- [Data README](../data/README.md)

## Environment

Main package names are listed in:

- [requirements.txt](../requirements.txt)

The requirements file does not pin package versions, so exact rerun behavior may depend on the local environment.

## Generated Artifacts

Local reruns may create gitignored files in `artifacts/`, such as saved model objects and a small metadata file. These files are not committed in the public repository.
