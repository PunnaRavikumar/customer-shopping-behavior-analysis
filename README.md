# Customer Behavior Data Analytics Project

## Overview

This project provides an end-to-end data engineering and analytics solution to understand customer shopping habits, optimize marketing strategies, and track key business revenue drivers. Utilizing a dataset tracking customer demographics and purchase history, the pipeline includes data ingestion, programmatic **Exploratory Data Analysis (EDA) and cleaning in Python**, transactional storage migration into **MySQL**, advanced **SQL relational querying**, and a dynamic, interactive **business dashboard** for executive insights.

---

## Dataset

The project utilizes a comprehensive customer shopping behavior dataset capturing transactional and demographic attributes.

* **Size:** ~3,900 rows of customer records.
* **Key Features:** `Customer ID`, `Age`, `Gender`, `Item Purchased`, `Category`, `Purchase Amount (USD)`, `Location`, `Size`, `Color`, `Season`, `Review Rating`, `Subscription Status`, `Payment Method`, `Shipping Type`, `Discount Applied`, `Promo Code Used`, `Previous Purchases`, and `Frequency of Purchases`.

---

## Tools Used

| Phase | Tool / Technology | Purpose |
| --- | --- | --- |
| **Data Cleaning & EDA** | Python (Pandas, NumPy, Matplotlib) | Handling missing values, data type casting, and outlier detection. |
| **Database & Migration** | MySQL / `mysql-connector-python` | Database schema design, structured data migration, and indexing. |
| **Advanced Analytics** | SQL | Window functions, aggregations, and cohort behavior segmentation. |
| **Data Visualization** | Power BI / Tableau | Interactive dashboard building for business stakeholders. |

---

## Technical Workflow & SQL Insights

### 1. Python Data Pipeline & Cleaning

Using Python, the raw data was assessed for structural integrity:

* Handled inconsistent formatting and verified data types (e.g., converting continuous variables, mapping categorical strings).
* Exported the clean, structured dataset into an optimized `.csv` file prepared for relational database schema injection.

### 2. Advanced SQL Deep Dives

After migrating the clean data to a MySQL instance, advanced analytics queries were executed to extract hidden patterns. Examples include:

* **Revenue Distribution by Age Group:** Segmenting customers into demographic buckets (e.g., 18-25, 26-35, etc.) to pinpoint highest-value generations.
* **Subscription Status Analytics:** Evaluating if subscribed members generate a significantly higher Customer Lifetime Value (CLV) compared to non-subscribers.
* **Window Functions for Ranking:** Utilizing `DENSE_RANK()` and `PARTITION BY` to identify top-performing product categories within each geographic location or season.

```sql
-- Example: Window function analyzing running revenue contribution per category
SELECT 
    Category,
    `Item Purchased`,
    SUM(`Purchase Amount (USD)`) AS Total_Revenue,
    RANK() OVER(PARTITION BY Category ORDER BY SUM(`Purchase Amount (USD)`) DESC) AS Product_Rank
FROM customer_behavior
GROUP BY Category, `Item Purchased`;

```

---

## Dashboard Insights

An interactive dashboard was constructed to bridge raw technical data with non-technical business decisions.

* **Executive Summary KPIs:** Tracks overall Revenue, Total Transactions, Average Review Rating, and Active Subscription Rates at a glance.
* **Demographic & Geographic Matrices:** Heatmaps highlighting purchase volumes across different states and regions alongside age distribution charts.
* **Behavioral Deep Dive:** Cross-filters allowing users to drill down into how specific shipping types or promotional code usage directly impact average order value (AOV).

---

## Key Results

* **Target Demographics:** Identified the top-performing age cohorts and genders driving over **[X]%** of total revenue, allowing for hyper-targeted marketing spend.
* **Subscription Value:** Proven that subscribers have a **[X]%** higher purchase frequency compared to guest checkouts, validating the push for loyalty program expansions.
* **Seasonal Optimization:** Uncovered that specific product categories experience predictable seasonal spikes, offering logistics and inventory management a clear blueprint for stock optimization.

---

### How to Run This Project

1. **Clone the repository:** `git clone https://github.com/yourusername/customer-behavior-analytics.git`
2. **Setup Database:** Run the SQL scripts provided in the `/sql` directory to generate the database schema.
3. **Run Python Pipeline:** Execute `python data_pipeline.py` to clean and auto-migrate data into your local MySQL instance.
4. **Open Dashboard:** Load the dashboard file found under `/dashboard` using your preferred BI tool.
