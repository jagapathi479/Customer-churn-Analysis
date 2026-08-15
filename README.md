Customer Churn Analysis — Telecom Industry

Timeline: March 2025 – April 2025 Tools: Python, Pandas, NumPy, Matplotlib, Seaborn

Overview

This project analyzes the behavior of 7,043 telecom customers to identify the key patterns behind customer churn. Using tenure, contract type, and monthly charges as the core lenses, the analysis pinpoints which customer segments are most at risk of leaving — and quantifies just how concentrated that risk is.

The goal was to move beyond a single "overall churn rate" number and produce segment-level insights that a business team could actually act on.

Dataset
Source: IBM Telco Customer Churn dataset (also available via IBM Watson Analytics sample data)
File: WA_Fn-UseC_-Telco-Customer-Churn.csv
Size: 7,043 rows × 21 columns
Key fields: tenure, Contract, MonthlyCharges, TotalCharges, PaymentMethod, InternetService, Churn
What Was Done
Data Cleaning
Converted TotalCharges from string to numeric, coercing invalid entries to NaN
Dropped rows with missing values (~11 rows, customers with 0 tenure)
Mapped Churn from Yes/No to 1/0
Feature Engineering
TenureBand — grouped tenure into 0-3, 4-12, 13-24, 25-48, 49-72 month bands
ContractTypeBucket — grouped contracts into Short-Term, Mid-Term, Long-Term
AvgMonthlySpend — total charges normalized by tenure, for a fairer spend comparison across customers
IsNewCustomer — binary flag for customers with ≤3 months tenure
Visualizations (11 total)
Churn distribution
Tenure vs. Churn
Monthly Charges distribution by Churn
Correlation heatmap
Churn rate by Contract Type
Churn rate by Tenure Band
Churn rate by Contract Type Bucket
Monthly Charges vs. Total Charges (colored by churn)
Churn by Internet Service type
Churn by Payment Method
Monthly Charges by Contract Type

All charts are auto-saved to a churn_charts/ folder when the script runs.

Key Findings
Month-to-month contracts churn far more than one-year or two-year contracts.
New customers are the highest-risk group — churn rate drops sharply as tenure increases.
A large share of all churned customers are new (≤3 months tenure) on month-to-month plans — the single highest-risk segment in the dataset.
Higher Monthly Charges correlate with higher churn, suggesting price sensitivity plays a role.
Business Recommendations
Prioritize retention outreach for customers in their first 3 months on month-to-month contracts.
Offer incentives (discounts, perks) to move month-to-month customers onto one-year contracts.
Review pricing tiers for high-MonthlyCharges customers, where churn risk is elevated.
How to Run
bash
pip install pandas numpy matplotlib seaborn
python customer_churn_analysis.py

Update the file path at the top of the script to point to your local copy of the dataset, then run. All charts and a summary text file will be generated in the churn_charts/ folder.

Limitations
This is an observational analysis, not a causal one — it identifies correlation, not proof that changing a customer's contract causes them to stay.
Single point-in-time snapshot; no seasonal or trend data.
No cost data included, so retention campaign ROI isn't calculated — only where to target one.
Possible Next Steps
Build a predictive model (logistic regression / random forest) to score churn risk per customer.
Run statistical significance tests (chi-square, t-test) to confirm segment differences aren't due to chance.
Incorporate cost/revenue data to estimate ROI of proposed retention actions.
