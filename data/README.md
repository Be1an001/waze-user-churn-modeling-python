# Data Note

## Dataset used in this project

This project uses **`waze_dataset.csv`**, a synthetic user-level churn dataset used in the Coursera Google Advanced Data Analytics Waze project.

## Public repo note

The raw CSV file is **not included** in this public repository.

I kept the public version this way because the dataset comes from a course-provided learning project, and I do not want to assume redistribution rights without a clear public license.

## Source note

The dataset source is described in the project files as:

- synthetic Waze user behavior data
- provided through the Coursera / Google Advanced Data Analytics learning project
- used here as an educational portfolio rewrite

Related course pages:

- [The Nuts and Bolts of Machine Learning (Coursera)](https://www.coursera.org/learn/the-nuts-and-bolts-of-machine-learning)
- [Google Advanced Data Analytics Certificate](https://grow.google/certificates/advanced-data-analytics/)

## Expected filename

If you have access to the course dataset, keep the file name as:

`waze_dataset.csv`

## How the code reads the data

The main notebook supports two simple ways:

1. **Colab upload**
2. **Local fallback** to a file named `waze_dataset.csv`

For the local fallback, place `waze_dataset.csv` in the repo root so the notebook can read it as `waze_dataset.csv`.

## Raw columns in the dataset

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

## Project data size

- raw data: **14,999 rows**
- missing target labels: **700**
- modeling data after dropping missing target rows: **14,299 rows**

## Reproduction note

If you want to rerun this project yourself, use your own local copy of `waze_dataset.csv` from the course materials, place it in the repo root, and follow the notebook loading step.
