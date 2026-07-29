# DoorDash Delivery Performance and Revenue Analysis

An end-to-end portfolio project analyzing 3,280 completed DoorDash deliveries from February 2025 through June 2026. The project uses Python to clean, validate, explore, and interpret real operational data, then translates the findings into a three-page interactive Power BI dashboard and business recommendations.

## Dashboard Preview

### Executive Overview

![Executive Overview](assets/dashboard/executive-overview.png)

### Operational Performance

![Operational Performance](assets/dashboard/operational-performance.png)

### Merchant and Order Analysis

![Merchant and Order Analysis](assets/dashboard/merchant-order-analysis.png)

## Business Problem

Advice for delivery drivers is often based on anecdotal experience. This project asks what my own delivery history shows about when I worked, which merchants appeared most often, what affected delivery duration, and how monthly activity related to revenue.

## Tools

- Python
- pandas and NumPy
- Matplotlib
- Jupyter Notebook
- Power BI, Power Query, data modeling, and DAX
- Git and GitHub

## Key Findings

- Dinner accounted for 47.59% of completed deliveries; 6:00 PM was the busiest hour with 550 deliveries.
- Saturday was the highest-volume weekday with 762 deliveries.
- Median operational times were approximately 16 minutes waiting for pickup, 13 minutes driving, and 31 minutes total.
- Pickup wait had the strongest relationship with total order time: 0.995 in the full dataset and 0.801 within typical operations.
- Monthly revenue and delivery volume had a 0.994 correlation, indicating that monthly earnings were driven primarily by completed-delivery volume.
- Customer order value was only weakly related to item count because merchant-specific practices—including complimentary sauce packets—affected recorded quantities.

## Most Important Data-Quality Discovery

The exported DoorDash timestamps were stored in UTC. Initial charts incorrectly suggested that late night was the busiest period. Ten manually recorded deliveries were used to validate the timestamps, which were then converted to Pacific Time before rebuilding hourly and meal-period features. The corrected analysis showed a realistic dinner peak.

## Repository Structure

```text
DoorDash-Delivery-Analytics/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   └── 02_Exploratory_Data_Analysis.ipynb
├── data/
│   ├── README.md
│   └── monthly_revenue.csv
├── dashboard/
│   ├── DoorDash_Delivery_Analytics_Dashboard.pbix
│   └── README.md
└── assets/
    └── dashboard/
        ├── executive-overview.png
        ├── operational-performance.png
        └── merchant-order-analysis.png
```

## Run Locally

1. Create and activate a Python virtual environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Place the private DoorDash export in `data/dasher_delivery_information.csv`.
4. Run Notebook 1 to create `data/doordash_clean.csv` and `data/monthly_revenue.csv`.
5. Run Notebook 2 from top to bottom to reproduce the analysis and charts.

## Analytical Workflow

1. Inspected missing values, duplicates, order statuses, and data types.
2. Validated timestamps and converted UTC values to Pacific Time.
3. Engineered calendar, meal-period, order-value, and duration features.
4. Investigated extreme durations and merchant-specific data anomalies.
5. Compared complete data with an IQR-filtered typical-operations view.
6. Connected monthly delivery totals to separately recorded monthly revenue.
7. Built a star-style Power BI model with a month dimension, delivery-level fact table, and separate monthly revenue table.
8. Created DAX measures and a three-page interactive dashboard covering executive, operational, and merchant performance.

## Limitations

The source data does not include hours worked, mileage, declined offers, individual delivery payouts, or tips. Customer subtotal is not driver earnings. Monthly revenue comparisons are descriptive and should not be interpreted as causal profitability analysis.

The detailed delivery-level dataset is excluded from the public repository because it reveals personal work patterns and location history. Run the notebooks locally to regenerate tables and visualizations from the private source data.

## Dashboard

The completed report is available at [`dashboard/DoorDash_Delivery_Analytics_Dashboard.pbix`](dashboard/DoorDash_Delivery_Analytics_Dashboard.pbix). See [`dashboard/README.md`](dashboard/README.md) for page descriptions, measures, methodology, and usage notes.
