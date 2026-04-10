# Scripts

This folder keeps the original code files used for the public portfolio version of the project.

## Files

- [01_waze-portfolio-notebook.ipynb](01_waze-portfolio-notebook.ipynb)  
  Main notebook version and primary rerun path. This is the easiest file to read if you want the full step-by-step workflow.

- [02_waze-portfolio-script.py](02_waze-portfolio-script.py)  
  Python script mirror exported from the notebook workflow. I keep it here as a companion code view, not as the main local rerun path.

## Which file to read first

If you are a recruiter, interviewer, or GitHub visitor, I recommend reading these in this order:

1. [Project walkthrough](../walkthrough/project-walkthrough.md)
2. [Portfolio report PDF](../reports/waze-user-churn-portfolio-report.pdf)
3. [Notebook](01_waze-portfolio-notebook.ipynb)
4. [Python script](02_waze-portfolio-script.py)

## Data loading note

The project uses a file named `waze_dataset.csv`.

In the code, the dataset is read by:
- Colab upload
- or local fallback to `waze_dataset.csv`

For the local fallback, place `waze_dataset.csv` in the repo root so it can be read as `waze_dataset.csv`.

See the full data note here:

- [Data note](../data/README.md)

## Environment

Main packages used in this project are listed in:

- [requirements.txt](../requirements.txt)

Local reruns may also create gitignored files in `artifacts/`, such as saved model objects and a small metadata file.
