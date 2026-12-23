# Project 03: Sales Trend Analysis for an E-commerce Business

**InternCircle Project 03: Customer Churn / Sales Trend Analysis**

## Important disclosure
The dataset in this project is **synthetic (simulated)**. It was generated in Python with NumPy and Pandas, using a fixed random seed (42), so the same file is produced every time. It does not represent real customers or real sales.

**This is a sales trend analysis, not a churn prediction project.** No machine-learning model is trained or evaluated.

## Objectives
- Monthly revenue trends and month-over-month growth
- Best-performing product categories
- Most valuable customers and the revenue share of the top 10%
- Three business recommendations based on the results

## Key results (seed 42)
- 2,400 orders, 320 customers, total revenue $241,812.76, average order value $100.76
- Best month: November 2025 ($38,903.59). Worst month: January 2025 ($13,842.47)
- Electronics is the top category (41.6% of revenue). Books is the lowest (5.4%)
- The top 10% of customers (32) produced 36.2% of revenue

## Folder structure
```
Project_03_Sales_Trend_Analysis/
├── Project_03_Sales_Trend_Analysis.ipynb   # Full analysis (executed, all outputs shown)
├── Business_Brief.pdf                      # One-page brief for non-technical managers
├── Business_Brief.md                       # Same brief in Markdown
├── README.md                               # This file
├── requirements.txt                        # Library versions
├── data/
│   └── ecommerce_orders_generated.csv      # Generated dataset (2,400 rows)
└── outputs/
    ├── monthly_revenue_trend.png
    ├── category_revenue.png
    ├── monthly_category_heatmap.png
    ├── customer_distribution.png
    ├── top_customers.png
    ├── monthly_revenue_and_growth.csv
    ├── category_summary.csv
    └── monthly_category_pivot.csv
```

## How to run
1. Install the requirements: `pip install -r requirements.txt`
2. Open the notebook: `jupyter notebook Project_03_Sales_Trend_Analysis.ipynb`
3. Run all cells (Cell > Run All). The notebook regenerates `data/` and writes every chart and CSV to `outputs/`. All paths are relative, so run it from the project folder.

## Dataset columns
| Column | Description |
|---|---|
| order_id | Unique order identifier (ORD00001 to ORD02400) |
| order_date | Order date, January to December 2025 |
| customer_id | Customer identifier (C0001 to C0320) |
| category | Electronics, Fashion, Home or Books |
| amount | Order amount in dollars |

## Notes
- Each customer has at least one order. Customer activity is skewed, so some customers order much more often than others.
- Monthly growth for January is blank because there is no earlier month to compare with.
- The monthly revenue jump in November is a deliberate seasonal pattern in the simulation. It should not be read as a real business result.
