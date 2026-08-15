# 📊 Customer Churn Analysis — Telecom Industry

> **An exploratory data analysis project identifying high-risk telecom customer segments and translating churn patterns into actionable retention strategies.**

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Data%20Processing-013243?logo=numpy)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-76b5c5)](https://seaborn.pydata.org/)

---

## 🎯 Project Overview

Customer churn is one of the most important challenges in the telecom industry because acquiring a new customer is generally more expensive than retaining an existing one.

This project analyzes **7,043 telecom customers** to understand:

* Which customer segments have the highest churn risk?
* How does **tenure** influence churn?
* Does **contract type** affect customer retention?
* Is there a relationship between **monthly charges and churn**?
* Which customer groups should a telecom company prioritize for retention campaigns?

Rather than focusing only on the overall churn rate, this analysis breaks customers into meaningful segments to identify **where churn risk is concentrated**.

### 📌 Business Objective

> **Identify the customer segments most likely to churn and provide data-driven recommendations that can help a telecom business improve customer retention.**

---

## 📂 Dataset

**Source:** IBM Telco Customer Churn Dataset

**File:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

| Attribute       | Details                                                  |
| --------------- | -------------------------------------------------------- |
| Customers       | 7,043                                                    |
| Features        | 21 columns                                               |
| Industry        | Telecommunications                                       |
| Target Variable | `Churn`                                                  |
| Key Features    | `tenure`, `Contract`, `MonthlyCharges`, `TotalCharges`   |
| Other Variables | Payment Method, Internet Service, Demographics, Services |

### Important Columns

* `tenure` — Number of months the customer has stayed
* `Contract` — Month-to-month, one year, or two year
* `MonthlyCharges` — Customer's monthly bill
* `TotalCharges` — Total amount charged to the customer
* `PaymentMethod` — Customer payment method
* `InternetService` — Type of internet service
* `Churn` — Whether the customer left the company

---

# 🔎 Analytical Workflow

The project follows a practical Data Analyst workflow:

```text
Raw Dataset
     ↓
Data Inspection
     ↓
Data Cleaning
     ↓
Feature Engineering
     ↓
Exploratory Data Analysis
     ↓
Customer Segmentation
     ↓
Churn Pattern Identification
     ↓
Business Insights
     ↓
Retention Recommendations
```

---

## 🧹 1. Data Cleaning

The dataset was inspected for:

* Missing values
* Incorrect data types
* Duplicate records
* Invalid numerical values
* Inconsistent categorical values

### Cleaning Steps

**TotalCharges**

The `TotalCharges` column was initially stored as a string.

It was converted to numeric values using coercion:

```python
df["TotalCharges"] = pd.to_numeric(
    df["TotalCharges"],
    errors="coerce"
)
```

Rows containing invalid/missing `TotalCharges` values were removed.

Approximately **11 records** were affected, corresponding to customers with zero tenure.

### Churn Encoding

The target variable was converted from categorical values to binary values:

```text
Yes → 1
No  → 0
```

This made the variable easier to analyze quantitatively.

---

# ⚙️ 2. Feature Engineering

Additional analytical features were created to make customer segmentation more meaningful.

### TenureBand

Customers were grouped according to their tenure:

| Tenure       | Segment     |
| ------------ | ----------- |
| 0–3 months   | New         |
| 4–12 months  | Early       |
| 13–24 months | Developing  |
| 25–48 months | Established |
| 49–72 months | Long-Term   |

This allows churn behavior to be analyzed across different stages of the customer lifecycle.

### ContractTypeBucket

Contract types were grouped into broader categories:

```text
Month-to-month → Short-Term
One year       → Mid-Term
Two year       → Long-Term
```

### AvgMonthlySpend

A normalized spending metric was created using:

```text
AvgMonthlySpend = TotalCharges / Tenure
```

This provides a more comparable view of customer spending across customers with different tenure lengths.

### IsNewCustomer

A binary indicator was created:

```text
Tenure ≤ 3 months → 1
Tenure > 3 months → 0
```

This helps isolate customers in the earliest stage of the customer lifecycle.

---

# 📊 3. Exploratory Data Analysis

A total of **11 visualizations** were created to investigate churn behavior.

### Visualization Coverage

1. Churn Distribution
2. Tenure vs. Churn
3. Monthly Charges Distribution by Churn
4. Correlation Heatmap
5. Churn Rate by Contract Type
6. Churn Rate by Tenure Band
7. Churn Rate by Contract Type Bucket
8. Monthly Charges vs. Total Charges
9. Churn by Internet Service
10. Churn by Payment Method
11. Monthly Charges by Contract Type

All visualizations are automatically saved to:

```text
churn_charts/
```

---

# 💡 Key Findings

## 1. Contract Type Is a Major Churn Indicator

Customers on **month-to-month contracts** show substantially higher churn compared with customers on one-year and two-year contracts.

### Business Interpretation

Customers without a long-term commitment appear to have a lower switching barrier and may be more likely to leave.

### Recommended Action

Create targeted campaigns encouraging month-to-month customers to move toward longer-term contracts.

---

## 2. New Customers Are the Highest-Risk Group

Churn is concentrated among customers with shorter tenure.

The risk decreases substantially as customers remain with the company longer.

### Business Interpretation

The first few months represent a critical stage in the customer lifecycle.

### Recommended Action

Introduce an **early-life customer retention program**, especially during the first 3 months.

---

## 3. The Highest-Risk Segment Is Highly Concentrated

A particularly important segment is:

> **New customers (≤3 months tenure) + Month-to-month contracts**

This combination represents the strongest concentration of churn risk identified in the analysis.

### Recommended Action

Prioritize this segment for proactive retention outreach.

Possible interventions include:

* Welcome incentives
* Personalized onboarding
* Service-quality follow-ups
* Temporary discounts
* Upgrade incentives
* Customer satisfaction surveys

---

## 4. Higher Monthly Charges Are Associated With Higher Churn

Customers with higher `MonthlyCharges` show elevated churn levels.

### Business Interpretation

This may indicate:

* Price sensitivity
* Perceived value concerns
* Expensive service packages
* Competitive pricing pressure

However, this analysis identifies an **association rather than causation**.

### Recommended Action

Review high-value/high-charge customers and investigate whether pricing, service usage, or perceived value is contributing to churn.

---

# 📌 Business Recommendations

Based on the analysis, the telecom company should prioritize:

### 🥇 1. Protect New Customers

Focus retention efforts on customers within their first **3 months**.

### 🥈 2. Reduce Month-to-Month Churn

Create incentives for month-to-month customers to transition to longer contracts.

### 🥉 3. Monitor High-Charge Customers

Review customers with high monthly bills for potential pricing or value concerns.

### 4. Build Segment-Based Retention Campaigns

Instead of sending the same campaign to every customer, prioritize customers based on:

```text
Tenure
+
Contract Type
+
Monthly Charges
+
Service Type
```

This allows retention resources to be allocated where they are most likely to have an impact.

---

# 📈 Example Business Segmentation

A simple retention-priority framework could look like:

| Customer Segment             |  Risk Priority | Suggested Action                 |
| ---------------------------- | -------------: | -------------------------------- |
| ≤3 months + Month-to-month   |   🔴 Very High | Immediate retention outreach     |
| ≤12 months + Month-to-month  |        🔴 High | Onboarding + contract incentives |
| High monthly charges         | 🟠 Medium-High | Pricing/value review             |
| Established customers        |       🟢 Lower | Loyalty & upselling              |
| Long-term contract customers |       🟢 Lower | Loyalty programs                 |

---

# 🛠️ Tech Stack

### Programming

* **Python**

### Data Analysis

* **Pandas**
* **NumPy**

### Data Visualization

* **Matplotlib**
* **Seaborn**

### Analytical Techniques

* Data cleaning
* Missing-value handling
* Feature engineering
* Customer segmentation
* GroupBy analysis
* Correlation analysis
* Distribution analysis
* Churn-rate analysis
* Business insight generation

---

# 📁 Project Structure

```text
customer-churn-analysis/
│
├── 📄 customer_churn_analysis.py
├── 📄 WA_Fn-UseC_-Telco-Customer-Churn.csv
├── 📄 README.md
│
├── 📂 churn_charts/
│   ├── churn_distribution.png
│   ├── tenure_vs_churn.png
│   ├── monthly_charges_by_churn.png
│   ├── correlation_heatmap.png
│   ├── churn_by_contract.png
│   ├── churn_by_tenure_band.png
│   ├── churn_by_contract_bucket.png
│   ├── monthly_vs_total_charges.png
│   ├── churn_by_internet_service.png
│   ├── churn_by_payment_method.png
│   └── monthly_charges_by_contract.png
│
└── 📄 churn_summary.txt
```

---

# 🚀 How to Run

## 1. Clone the Repository

```bash
git clone <your-repository-url>
cd customer-churn-analysis
```

## 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

## 3. Update Dataset Path

Open:

```text
customer_churn_analysis.py
```

and update the dataset path if necessary.

Example:

```python
DATA_PATH = "WA_Fn-UseC_-Telco-Customer-Churn.csv"
```

## 4. Run the Analysis

```bash
python customer_churn_analysis.py
```

The script will generate:

```text
churn_charts/
```

containing all visualizations and a summary output.

---

# 📊 Project Outputs

The analysis produces visual evidence for:

```text
Customer Churn
      │
      ├── Tenure
      ├── Contract Type
      ├── Monthly Charges
      ├── Internet Service
      ├── Payment Method
      └── Customer Lifecycle
```

The objective is not simply to determine **"how many customers churned?"**

Instead:

> **"Which customers are most likely to churn, why might they be at risk, and where should the business focus its retention efforts?"**

---

# ⚠️ Limitations

This project is an **observational analysis**, so the identified relationships should not be interpreted as causal effects.

### Key limitations:

* The dataset represents a single point-in-time snapshot.
* No seasonal or longitudinal trend analysis is available.
* Retention campaign costs are not included.
* Revenue/profit impact of churn is not directly calculated.
* Correlation does not establish causation.
* Customer satisfaction and service-quality variables may not fully explain churn behavior.

---

# 🔮 Future Improvements

The next phase of the project could move from descriptive analytics toward predictive analytics.

### 1. Churn Prediction Model

Build machine-learning models such as:

```text
Logistic Regression
Random Forest
Gradient Boosting
XGBoost
```

to estimate individual customer churn probability.

### 2. Customer Risk Scoring

Create a churn-risk score:

```text
Customer
   ↓
ML Model
   ↓
Churn Probability
   ↓
Risk Segment
   ↓
Retention Action
```

For example:

```text
0–30%   → Low Risk
30–60%  → Medium Risk
60–80%  → High Risk
80–100% → Very High Risk
```

### 3. Statistical Testing

Use statistical tests to validate whether observed differences are statistically significant.

Potential tests:

* Chi-square test for categorical variables
* T-test for numerical variables
* Mann-Whitney U test where appropriate

### 4. Retention ROI Analysis

Add campaign cost and customer revenue data to estimate:

```text
Expected Revenue Saved
        -
Retention Campaign Cost
        =
Retention ROI
```

This would help convert the analysis into a more complete **business decision-support system**.

---

# 🎓 Skills Demonstrated

This project demonstrates practical experience with:

* Python for data analysis
* Pandas data manipulation
* NumPy numerical operations
* Data cleaning
* Missing-value handling
* Feature engineering
* Exploratory Data Analysis (EDA)
* Customer segmentation
* Statistical reasoning
* Data visualization
* Business problem solving
* Translating analytical findings into business recommendations

---

# 👨‍💻 Author

**Jagapathi Tankala**

Aspiring **Data Analyst | Python | SQL | Power BI | Excel | Data Analytics**

---

## ⭐ If you found this project useful

Feel free to ⭐ star the repository and explore the analysis.

**More data analytics projects coming soon.**
