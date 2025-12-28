# Retail EDA & KPI Pipeline

## Overview
This project performs exploratory data analysis on a large-scale synthetic retail dataset (~1,000,000 transactions) to calculate key business KPIs and demonstrate a clean, reproducible data analysis pipeline.

## Dataset
- Source: Synthetic retail transactions
- Rows: 1,000,000 (full dataset not included; sample provided)
- Columns include:
  - Transaction_ID, Customer_Name, Product, Total_Items, Total_Cost
  - Payment_Method, City, Store_Type, Discount_Applied, Customer_Category
  - Season, Promotion, date, time

## Pipeline
1. Data loading
2. Cleaning (duplicates, nulls, invalid values)
3. Feature extraction (e.g., separating date and time)
4. KPI computation
5. Aggregation
6. Results output in tables

## Key Insights
- Total revenue and average order value
- Revenue by city and customer category
- Observed uniformity in the dataset distributions (likely synthetic)
- Average revenue by season
- Revenue by Season
- Sales by store type

## Files
- `analysis.ipynb` — the clean notebook
- `data/sample_dataset.csv` — sample dataset (1,000 rows)

## Limitations
The dataset exhibits highly uniform distributions across multiple dimensions, so visualizations are minimal and analysis focuses on methodology rather than strong business insights.
