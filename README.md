
Sai Teja <tejasai1605@gmail.com>
1:17 PM (5 minutes ago)
to me

# Telco Customer Churn Analysis (Python & Power BI)

An end-to-end data analytics project analyzing customer churn drivers and monthly revenue impact for a telecommunications company, combining Python data cleaning/EDA with an interactive Power BI dashboard.

## Dashboard Preview
![Telco Customer Churn Dashboard](dashboard_preview.png)

## Key Metrics (KPIs)
* **Total Customers:** 7K (7,043)
* **Churned Customers:** 2K (1,869)
* **Overall Churn Rate:** 26.54%
* **Monthly Revenue Lost:** $139.13K

## Key Insights
* **Contract Type:** Month-to-month contracts experience the highest churn rate (~42.7%), while two-year contracts show the strongest retention (~2.8%).
* **Customer Tenure:** Churn is heavily concentrated among newer customers (0–12 months) and drops steadily as tenure increases.
* **Internet Service:** Fiber optic subscribers churn at a significantly higher rate than DSL or no-internet customers, signaling potential pricing or service-quality friction.
* **Payment Method:** Interactive filtering by payment method highlights elevated churn among Electronic Check users compared to automatic payment methods.

## Tools & Skills Used
* **Python (Pandas, Matplotlib/Seaborn):** Data cleaning, handling missing `TotalCharges` values, feature engineering (`Tenure_Group`, `Churn_Flag`), and exploratory data analysis (`churn_eda_summary.png`).
* **Power BI & DAX:** Custom DAX measures (`Total Customers`, `Churned Customers`, `Churn Rate`, `Monthly Revenue Lost`), KPI cards, interactive `PaymentMethod` slicer, and executive dashboard design.

## Repository Files
* `WA_Fn-UseC_-Telco-Customer-Churn.csv` — Raw dataset
* `cleaned_telco_churn.csv` — Cleaned and engineered dataset used in Power BI
* `Customer_Churn_Dashboard.pbix` — Interactive Power BI dashboard file
* `dashboard_preview.png` — Final Power BI dashboard screenshot
* `churn_eda_summary.png` — Python EDA summary visual
