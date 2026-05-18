# Data Note

## Dataset Used in This Project

This project uses `waze_dataset.csv`, a synthetic user-level churn dataset from the Coursera Google Advanced Data Analytics Waze learning case.

The data is used here for an educational portfolio rebuild. It should not be described as real Waze production data or as data collected from a real stakeholder project.

## Public Data Availability

The raw CSV file is not included in this public repository.

I kept the public version this way because the dataset comes from a course-provided learning project, and I do not want to assume redistribution rights without a clear public license.

## Expected Filename

If you have access to the course dataset, keep the file name as:

```text
waze_dataset.csv
```

For the local fallback workflow, place the file in the repository root so the notebook can read it as `waze_dataset.csv`.

## How the Code Reads the Data

The main notebook supports two data-loading paths:

1. Colab upload
2. Local fallback to `waze_dataset.csv`

The exported Python script mirrors the notebook workflow, but the notebook is the primary review and rerun artifact for this repository.

## Raw Columns

The original raw dataset has 13 columns:

- `ID`
- `label`
- `sessions`
- `drives`
- `total_sessions`
- `n_days_after_onboarding`
- `total_navigations_fav1`
- `total_navigations_fav2`
- `driven_km_drives`
- `duration_minutes_drives`
- `activity_days`
- `driving_days`
- `device`

## Target and Modeling Scope

- Target column: `label`
- Encoded modeling target: `label2`
- Positive class: churned users
- Raw data size: **14,999 rows**
- Missing target labels: **700 rows**
- Modeling data after dropping missing target rows: **14,299 labeled users**
- Final modeling features: **28 predictors**

The project treats churn prediction as a ranking and retention-prioritization problem. It does not claim to be a production churn system.

## Data Quality Notes

The executed notebook output shows:

- only `label` had missing values
- there were **700** missing target labels
- duplicate rows reported: **0**
- churn rate across train, validation, and test splits was about **17.7%**

Rows with missing target labels were dropped before modeling.

## Reproducibility Notes

To rerun the project, use your own local copy of `waze_dataset.csv` from the course materials and follow the notebook loading step.

Package names are listed in [../requirements.txt](../requirements.txt), but versions are not pinned. Local reruns may create gitignored files in `artifacts/`.

## Source Context

The dataset source is described in this repository as:

- synthetic Waze user behavior data
- provided through the Coursera / Google Advanced Data Analytics learning project
- used here as an individual educational portfolio rebuild

Related course pages:

- [The Nuts and Bolts of Machine Learning (Coursera)](https://www.coursera.org/learn/the-nuts-and-bolts-of-machine-learning)
- [Google Advanced Data Analytics Certificate](https://grow.google/certificates/advanced-data-analytics/)
