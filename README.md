# Hotel Booking Cancellation Analysis

**Final Assessment — Unlocking the Power of Big Data**

Master in Business Analytics & Data Science | EU Business School

## 1. Project Overview

This project analyzes hotel booking cancellations using Databricks, PySpark, SQL, and Delta Lake.

The main objective is to understand how booking characteristics relate to cancellation rates and identify insights that may help hotel managers improve reservation management.

**Main Business Question:**

How do booking characteristics relate to hotel cancellations, and what insights can help hotel managers improve reservation management?

## 2. Dataset

- **Source:** Kaggle — Hotel Booking Demand
- **Records:** 119,390
- **Original columns:** 32
- **Hotel types:** City Hotel and Resort Hotel
- **Target variable:** `is_canceled` (1 = canceled, 0 = not canceled)

The dataset contains information about booking characteristics, customer segments, reservation history, and cancellation outcomes.

## 3. Technologies Used

- **Databricks:** Data processing, notebooks, and interactive dashboard
- **PySpark:** Data ingestion, cleaning, and preparation
- **SQL:** Cancellation analysis and aggregations
- **Delta Lake:** Storage of processed data
- **Databricks Jobs:** Automated batch pipeline
- **PySpark MLlib:** Logistic Regression classification model
- **GitHub:** Project documentation and code sharing

## 4. Data Processing

The CSV file was uploaded to a Databricks Volume and loaded using PySpark.

The main preparation steps included:

- Identifying missing values stored as text placeholders, such as `"NULL"` and `"NA"`.
- Converting these placeholders into actual null values.
- Converting the `children` column to a numeric type.
- Creating `lead_time_group` to categorize booking lead time.
- Identifying 31,994 identical rows and preserving them because the dataset does not contain a unique booking identifier.

The resulting dataset contains **119,390 records and 33 columns** and was saved as a Delta table.

## 5. SQL Analysis and Key Findings

Three business questions were analyzed using SQL.

### Cancellation Rate by Hotel Type

- City Hotel: **41.73%**
- Resort Hotel: **27.76%**

City Hotels showed higher cancellation rates than Resort Hotels.

### Cancellation Rate by Booking Lead Time

- 0–7 days: **9.63%**
- 8–30 days: **27.86%**
- 31–90 days: **37.70%**
- 91+ days: **50.65%**

Cancellation rates increased with booking lead time. Reservations made further in advance had higher cancellation rates in this dataset.

### Cancellation Rate by Market Segment

- Groups: **61.06%**
- Online TA: **36.72%**
- Offline TA/TO: **34.32%**
- Direct: **15.34%**

Group bookings showed high cancellation rates, while direct bookings had considerably lower rates.

These findings describe associations in historical data and do not establish causality.

## 6. Interactive Dashboard

An interactive dashboard was created and published in Databricks.

It contains three visualizations:

1. Cancellation Rate by Hotel Type
2. Cancellation Rate by Booking Lead Time
3. Cancellation Rate by Market Segment

An interactive **Hotel Type** filter allows users to compare City Hotel and Resort Hotel results.

[View the published Databricks dashboard](https://dbc-abc67f5e-6faf.cloud.databricks.com/dashboardsv3/01f1f2b53a341c94ae4c52c27c7c0eff/published?o=7474657226405256)

*Note: Access to the live dashboard is restricted by Databricks workspace permissions.*

## 7. Bonus 1 — Automated Data Pipeline

A Databricks Job was created to automate CSV ingestion, data cleaning, and Delta table storage.

- **Job:** `Hotel_Booking_Data_Pipeline`
- **Task:** `process_hotel_bookings`
- **Compute:** Serverless
- **Execution:** On-demand batch processing
- **Result:** Successfully completed

The pipeline stores its output in a separate Delta table, `main.hotel_analytics.bookings_pipeline_demo`, without overwriting the main analytics table.

## 8. Bonus 2 — Machine Learning

A simple Logistic Regression model was trained using PySpark MLlib to predict hotel booking cancellations.

Four features were selected:

- `lead_time`
- `adults`
- `previous_cancellations`
- `stays_in_week_nights`

The dataset was divided into approximately 80% training data and 20% testing data.

### Model Results

| Metric | Result |
|---|---:|
| AUC-ROC | 0.693 |
| Accuracy | 66.6% |
| Weighted Precision | 0.666 |
| Weighted Recall | 0.666 |
| Cancellation Recall | 21.8% |

The model correctly identified 1,960 out of 8,990 actual cancellations in the test set.

The AUC-ROC indicates moderate predictive discrimination, but the low cancellation recall shows that many cancellations were missed.

This is an educational model rather than a production-ready solution. Its limitations include the small number of features and the random train-test split, which may contain identical booking records.

## 9. Repository Files

| File | Description |
|---|---|
| `Hotel_Booking_Analysis.ipynb` | Data ingestion, cleaning, Delta table creation, and SQL analysis |
| `Hotel_Booking_Automated_Pipeline.ipynb` | Automated data processing notebook |
| `Hotel_Booking_ML_Bonus.ipynb` | Logistic Regression training and evaluation |

## 10. Conclusion

The project demonstrates how Databricks, PySpark, SQL, and Delta Lake can be combined to analyze hotel booking cancellations and support data-driven business decisions.

The results highlight booking lead time, hotel type, and market segment as useful dimensions for understanding cancellation patterns.

The two optional components also demonstrate batch workflow automation and a basic application of Machine Learning.
