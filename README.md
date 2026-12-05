# Telco Customer Churn Prediction

Machine learning coursework: binary classification to predict whether a telecom customer will churn.

**Student ID:** 202300329

## Dataset

- **Name:** IBM Telco Customer Churn
- **Dataset URL:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **File in this repo:** `WA_Fn-UseC_-Telco-Customer-Churn.csv` (7,043 rows, 21 columns)

## Personalised subsample

A stratified 80% subsample (5,634 rows) is drawn with `train_test_split(df, train_size=0.8, stratify=df["Churn"], random_state=202300329)`. The seed is my TKH student ID. All results come from this subsample.

## Files

- `telco_churn.ipynb`: full source code with outputs (data preparation, models and tuning, AI baseline comparison)
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`: the dataset

## How to run

1. Install the requirements: `pip install pandas scikit-learn matplotlib seaborn scipy jupyter`
2. Keep the CSV in the same folder as the notebook.
3. Open `telco_churn.ipynb` and run all cells.
