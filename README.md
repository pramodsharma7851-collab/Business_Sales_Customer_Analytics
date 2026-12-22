# Business Sales & Customer Analytics

An end-to-end customer shopping behavior analysis that combines Python-based data preparation and exploratory analysis, SQL queries for business questions, and a Power BI dashboard for interactive reporting.

## Project Overview

The project analyzes shopping patterns across 3,900 customers to uncover insights about revenue, customer segments, product performance, discounts, subscriptions, shipping preferences, and purchasing frequency.

The analysis uses the following tools and artifacts:

- Python and pandas for data cleaning and feature engineering
- PostgreSQL, MySQL, or SQL Server for database loading
- SQL for business analysis
- Power BI for visualization and dashboard reporting
- PDF and PowerPoint files for the written report and presentation

## Repository Contents

| File | Description |
| --- | --- |
| `customer_shopping_behavior.csv` | Source dataset containing 3,900 customer purchase records |
| `Customer_Shopping_Behavior_Analysis.ipynb` | Python notebook for cleaning, exploration, feature engineering, and database loading |
| `customer_behavior_sql_queries.sql` | SQL queries answering 10 business questions |
| `customer_behavior_dashboard (1).pbix` | Power BI interactive dashboard |
| `Customer Shopping Behavior Analysis.pdf` | PDF analysis report |
| `Customer-Shopping-Behavior-Analysis.pptx` | Presentation summarizing the analysis |
| `Business Problem  Document.pdf` | Project problem statement |

## Dataset

The dataset contains 18 columns describing customer demographics, products, purchases, promotions, subscriptions, shipping, and payment behavior.

Key fields include:

- `Customer ID`, `Age`, and `Gender`
- `Item Purchased`, `Category`, `Purchase Amount (USD)`, `Season`, and `Location`
- `Review Rating`, `Discount Applied`, and `Promo Code Used`
- `Subscription Status`, `Shipping Type`, and `Payment Method`
- `Previous Purchases` and `Frequency of Purchases`

The source data has 37 missing values, all in the `Review Rating` column.

## Analysis Workflow

The notebook performs the following steps:

1. Loads the CSV dataset with pandas.
2. Reviews data types and missing values.
3. Imputes missing review ratings using the median rating for each product category.
4. Converts column names to snake case.
5. Creates an `age_group` feature using four age segments:
   - Young Adult
   - Adult
   - Middle-aged
   - Senior
6. Converts purchase frequency labels into approximate days.
7. Loads the prepared data into a SQL database.

## Business Questions

`customer_behavior_sql_queries.sql` includes queries for:

- Revenue by gender
- Discount usage and above-average spending
- Products with the highest average review ratings
- Shipping-type purchase comparisons
- Subscriber spending and revenue
- Products with the highest discount rates
- Customer loyalty segmentation
- Top products in each category
- Repeat-buyer subscription behavior
- Revenue contribution by age group

## Power BI Dashboard

Open `customer_behavior_dashboard (1).pbix` in Power BI Desktop to explore the interactive dashboard. The dashboard provides a visual view of customer, sales, product, and subscription trends.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/pramodsharma7851-collab/Business_Sales_Customer_Analytics.git
cd Business_Sales_Customer_Analytics
```

### 2. Install Python dependencies

The notebook uses common data analysis and SQL libraries:

```bash
pip install pandas jupyter sqlalchemy psycopg2-binary pymysql pyodbc
```

### 3. Run the notebook

```bash
jupyter notebook Customer_Shopping_Behavior_Analysis.ipynb
```

Run the cells in order. Database connection examples for PostgreSQL, MySQL, and SQL Server are included in the notebook; replace the example credentials and connection values before loading data.

### 4. Run the SQL queries

Create or select a `customer` table with the cleaned dataset, then run the statements in `customer_behavior_sql_queries.sql` using PostgreSQL or an equivalent SQL environment.

## Tools

- Python
- pandas
- Jupyter Notebook
- SQL
- PostgreSQL
- MySQL
- Microsoft SQL Server
- Power BI
- Microsoft Excel
