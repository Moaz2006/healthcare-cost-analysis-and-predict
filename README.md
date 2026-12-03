# Healthcare Cost Analysis (Exploratory)

An exploratory analysis of annual healthcare costs for 50 patients, built as part of the Terno AI analytics challenge.

## Problem

A company that provides health insurance for its employees wants to estimate how much each employee will cost in healthcare per year, so it can plan its insurance budget. This project explores whether age, BMI, smoking status and chronic condition can predict annual cost.

## Dataset

`healthcare_costs.csv` has 50 rows and 6 columns:

| Column | Description |
|---|---|
| PatientID | Unique identifier (not used for modeling) |
| Age | Age in years |
| BMI | Body Mass Index |
| SmokingStatus | Smoker / Non-Smoker |
| ChronicCondition | Yes / No |
| AnnualCost | Yearly healthcare cost (target) |

## What I did

1. Checked data quality (no missing values, no duplicates).
2. Checked outliers with the IQR rule (one slight outlier, kept because the dataset is small and the value is realistic).
3. Exploratory data analysis: cost distribution, smoking vs. cost, chronic condition vs. cost, correlations.
4. Prepared the data (dropped PatientID, encoded categorical columns) and split it into train and test sets.
5. Trained Linear Regression, Ridge and Random Forest.
6. Evaluated with a train/test split, 5-fold cross-validation, and repeated cross-validation against a mean-prediction baseline.
7. Ran an OLS regression to test statistical significance of each factor.

## Key findings

- Smokers cost about 8% more on average, and patients with a chronic condition about 12% more.
- All models had a negative R2 on unseen data and did not clearly beat a baseline that always predicts the mean.
- Random Forest overfit (train R2 = 0.86, test R2 = -0.55).
- No factor was statistically significant (Age was closest, p = 0.081).

## Limitations

With only 50 patients, results are unstable and change with the train/test split. These findings are exploratory and should not be used for real budgeting decisions. A larger and richer dataset is needed.

## Files

- `notebook.ipynb`: the full analysis
- `blog_draft.md`: a short write-up of the project
- `healthcare_costs.csv`: the dataset

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels
jupyter notebook notebook.ipynb
```

## Tools

Python, pandas, scikit-learn, statsmodels, matplotlib.
