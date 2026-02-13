# Lab 4: Data Pre-Processing Workshop
**Course:** CSCM8000 - Machine Learning
**Group:** Group 3
**Lead Contributor:** Ali Cihan Ozdemir (9091405)
**Note on Participation:** This project was designated as a group assignment for Group 3. However, due to the non-attendance and zero contribution of the second member (Bartaula, Roshan), all engineering, documentation, and analysis were performed solely by Ali Cihan Ozdemir.

## Project Overview
This repository demonstrates essential data engineering techniques:
1. **Tidying:** Reshaping PEW and Billboard datasets using `pd.melt()`.
2. **Cleaning:** Handling missing values in the Cars dataset using `SimpleImputer` (Mean strategy).
3. **Outlier Detection:** Identifying and removing anomalies in the Diabetes dataset using Box Plots, Z-Scores ($|Z|>3$), and Inter-Quartile Range (IQR).

## Folder Structure
- `week5Lab_AliCihanOzdemir.ipynb`: Main analysis notebook.
- `CSVs/`: Directory containing raw data (`pew.csv`, `billboard.csv`, `cars.csv`).
- `requirements.txt`: Python dependencies.
- `.gitignore`: Git configuration.

## Replicability Instructions
To run this notebook in a clean environment:
1. Clone the repository.
2. Ensure you have Python 3.8+ installed.
3. Install dependencies: `pip install -r requirements.txt`.
4. Open the notebook and "Run All".