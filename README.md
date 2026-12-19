# Restaurant Sales and Customer Tipping Analysis

An exploratory data analysis project using restaurant transaction data to understand sales, customer tipping behavior, and revenue patterns.

## Project Overview

This project analyzes restaurant bills and tips with Python, pandas, Matplotlib, and Seaborn. The notebook cleans the data, calculates tip percentages, answers business questions, and visualizes relationships between spending, tips, party size, service period, day, and customer characteristics.

## Objectives

- Understand restaurant bill and tip patterns
- Identify the busiest days and service periods
- Compare lunch and dinner transactions
- Analyze customer tipping behavior
- Explore how party size, smoking status, and gender relate to tips
- Visualize the relationship between total bills and tips

## Dataset

The raw dataset contains **244 restaurant transactions** and the following fields:

| Column | Description |
| --- | --- |
| `total_bill` | Total bill amount |
| `tip` | Tip amount |
| `sex` | Customer gender in the raw dataset |
| `smoker` | Whether the customer smoked (`Yes`/`No`) |
| `day` | Day of the week |
| `time` | Service period (`Lunch`/`Dinner`) |
| `size` | Number of people in the party |

During cleaning, `sex` is renamed to `gender` and `size` to `party_size`. A calculated `tip_percentage` column is also added.

## Key Findings

After removing one duplicate record, the analysis contains **243 transactions**:

- Average tip: **$3.00**
- Average tip percentage: **16.08%**
- Highest recorded tip: **$10.00**
- Busiest day by transaction count: **Saturday** with 87 transactions
- Highest average tip amount by day: **Sunday** at approximately **$3.26**
- Highest average tip percentage by day: **Friday** at approximately **16.99%**
- Average dinner tip: **$3.10**
- Average lunch tip: **$2.74**
- Average tip percentage was higher for parties of one than for larger parties
- Smokers and non-smokers had very similar average tip amounts

These findings are descriptive and should not be interpreted as causal conclusions.

## Visualizations

The notebook includes:

- Average tip percentage by day
- Transaction counts by day and service period
- Tip percentage distribution
- Total bill versus tip, colored by service period
- Correlation heatmap for bill, tip, party size, and tip percentage



## Tools Used

- Python
- pandas
- Matplotlib
- Seaborn
- Jupyter Notebook


