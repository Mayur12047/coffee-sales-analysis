# Coffee Sales Data Analysis

A complete exploratory data analysis (EDA) of a coffee shop transaction dataset, built with **Pandas** and **NumPy**.

## Overview

This project analyzes coffee shop sales transactions to uncover patterns in revenue, product performance, payment methods, and customer behavior across different times of day, weekdays, and months.

## Dataset

The dataset (`Coffe_sales.csv`) contains the following columns:

| Column | Type | Description |
|---|---|---|
| `hour_of_day` | int64 | Hour when transaction occurred (6 to 22) |
| `cash_type` | object | Payment method: card or cash |
| `money` | float64 | Sale amount in local currency |
| `coffee_name` | object | Type of coffee ordered |
| `Time_of_Day` | object | Morning / Afternoon / Night |
| `Weekday` | object | Day of the week (Mon - Sun) |
| `Month_name` | object | Month name (Jan - Dec) |
| `Weekdaysort` | int64 | Numeric sort key for weekday |
| `Monthsort` | int64 | Numeric sort key for month |
| `Date` | datetime | Date of transaction |
| `Time` | datetime | Time of transaction |

## Analysis Sections

1. Import Libraries
2. Load Dataset
3. Data Types and Structure
4. Data Quality Check (missing values, duplicates, unique categories)
5. Descriptive Statistics
6. NumPy Revenue Statistics (mean, median, std, variance, skewness, kurtosis)
7. Coffee Product Analysis (revenue and order share by product)
8. Payment Method Analysis
9. Time of Day Analysis
10. Weekday Analysis
11. Monthly Analysis (month-over-month revenue change)
12. Hourly Sales Breakdown
13. Top Revenue Days
14. Correlation Matrix
15. Key Insights Summary

## Key Findings

**Product Performance**
- Americano with Milk has the highest order count (809), but Latte leads in total revenue (26,875.30) due to a higher average price.
- Espresso is the least ordered product (129 orders) and has the lowest average price (20.85).
- Hot Chocolate, Cappuccino, and Cocoa command the highest average prices (roughly 35.50–35.99).

**Time Patterns**
- 10:00 AM is the single busiest hour, with 328 orders.
- Evening transactions (19:00 onwards) have the highest average sale value.

*(See the notebook for the full breakdown by weekday, month, and payment method.)*

## Tech Stack

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Getting Started

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install pandas numpy jupyter
   ```
3. Update the `FILE_PATH` variable in the notebook to point to your local copy of `Coffe_sales.csv`
4. Run `coffee_sales_analysis.ipynb` in Jupyter

## Repository Structure

```
coffee-sales-analysis/
├── coffee_sales_analysis.ipynb
└── README.md
```
