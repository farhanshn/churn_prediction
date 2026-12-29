# churn_prediction
# Telco Customer Churn: Survival Analysis

Predicting when telecom customers will churn, using Cox regression and XGBoost survival models, with SHAP-based explanations.

## Problem statement
Which customers are likely to leave, and when? Active customers have not churned yet (censored data), so this is a survival analysis problem.

## Data
[scikit-learn/churn-prediction](https://huggingface.co/datasets/scikit-learn/churn-prediction) on Hugging Face: fictional IBM sample data, 7,043 customers. Save the CSV as `data/dataset.csv`.

## Features
| Feature | Description |
|---|---|
| `gender` | Male or Female |
| `SeniorCitizen` | 1 if the customer is a senior citizen |
| `Partner` | Has a partner |
| `Dependents` | Has dependents |
| `PhoneService` | Has phone service |
| `MultipleLines` | Has more than one phone line |
| `InternetService` | DSL, fiber optic or none |
| `OnlineSecurity` | Has the online security add-on |
| `OnlineBackup` | Has the online backup add-on |
| `DeviceProtection` | Has device protection |
| `TechSupport` | Has technical support |
| `StreamingTV` | Uses TV streaming |
| `StreamingMovies` | Uses movie streaming |
| `Contract` | Month-to-month, one year or two year |
| `PaperlessBilling` | Uses paperless billing |
| `PaymentMethod` | How the customer pays |
| `MonthlyCharges` | Current monthly bill |

**Target:** `tenure` (months as a customer) and `Churn` (Yes = left, No = still active).

**Excluded:** `customerID` (identifier) and `TotalCharges` (grows with tenure, so it leaks the answer). 11 customers with zero tenure are removed.

## Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/churn_survival.ipynb
```

## Results (5-fold cross-validation)
| Model | C-index |
|---|---|
| Cox | 0.865 ± 0.006 |
| XGBoost (Cox) | 0.866 ± 0.003 |
