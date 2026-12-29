# Report: Telco Customer Churn

## Goal
Rank customers by churn risk over time and find the main drivers.

## Method
- Removed customers with zero tenure and excluded TotalCharges.
- Scaled MonthlyCharges and one-hot encoded the categories.
- Compared Cox regression and XGBoost with 5-fold cross-validation.
- Explained XGBoost with SHAP.

## Results
Cox: C-index 0.865. XGBoost: 0.866.

![Kaplan-Meier](kaplan_meier.png)

![SHAP](shap_summary.png)

Contract type is the strongest factor. After 12 months, about 70% of month-to-month customers remain, compared with over 99% on longer contracts.

## Limitations
- The data is fictional.
- Features reflect each customer's latest status, so performance on new customers may be lower.
- Contract effects are associations, not proof of cause.

## Next step
Test whether offering incentives for longer contracts actually reduces churn (A/B test).
