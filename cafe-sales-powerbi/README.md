# Cafe Sales & Profit Analysis — Power BI

**Project type:** Beginner-friendly Power BI portfolio project  
**Tools:** Power BI Service, Power Query and DAX  
**Data:** 60 fictional cafe transactions from 1 October to 29 November 2026

## Business objective
Help a small cafe understand sales, profitability, product categories, branch performance and payment preferences.

This is a Power BI-focused project. The CSV is the source data; data preparation, calculations and reporting are completed in Power BI. No Python, SQL or external dashboard framework is required.

## Business questions
- Which product category generates the most sales and profit?
- Which branch contributes the most profit?
- Which payment method is most frequently used?
- What are total sales, total profit and average order value?
- Which products deserve a closer look based on sales and profit?

## Dataset
The file `data/Cafe_Sales.csv` contains 60 fictional transactions and 12 columns. It includes transaction date, product, category, quantity, unit price, sales, cost, profit, payment method, order type and branch. No real customer information is included.

## Expected results — validation checks

| KPI | Expected value |
|---|---:|
| Transactions | 60 |
| Units sold | 98 |
| Total sales | $518.70 |
| Total cost | $186.05 |
| Total profit | $332.65 |
| Average order value | $8.65 |
| Profit margin | 64.1% |

### Sales and profit by category

| Category | Sales | Profit | Transactions |
|---|---:|---:|---:|
| Food | $196.50 | $114.40 | 13 |
| Coffee | $125.20 | $86.10 | 20 |
| Cold Drinks | $100.80 | $70.50 | 15 |
| Bakery | $96.20 | $61.65 | 12 |

### Branch comparison

| Branch | Sales | Profit | Transactions |
|---|---:|---:|---:|
| CBD | $231.70 | $146.45 | 26 |
| Riverside | $151.00 | $97.50 | 17 |
| Northside | $136.00 | $88.70 | 17 |

### Payment methods

| Payment method | Transactions | Sales |
|---|---:|---:|
| Card | 37 | $315.20 |
| Mobile Pay | 12 | $104.40 |
| Cash | 11 | $99.10 |

## Recommended one-page report

- KPI cards: Total Sales, Total Profit, Total Orders and Profit Margin.
- Column chart: Sales by Category.
- Bar chart: Profit by Branch.
- Donut chart: Orders by Payment Method.
- Slicers: Transaction Date and Order Type.
- Optional table: Product, Units Sold, Total Sales and Total Profit.

## Project files

- [Download the CSV dataset](data/Cafe_Sales.csv)
- [DAX measures](powerbi/DAX_Measures.dax)
- [Power BI build guide](powerbi/Build_Guide.md)
- [Portfolio summary](portfolio/PROJECT_SUMMARY.md)

## Portfolio description
Created a Power BI report using a small synthetic cafe transaction dataset. Prepared and checked data types in Power Query, developed DAX measures for sales, profit, order volume, average order value and profit margin, and designed visuals to compare categories, branches and payment methods.

**Data disclaimer:** All transactions are fictional and generated for learning and portfolio practice. Results do not represent a real cafe.

**Project status:** Power BI report in development. The repository currently contains the dataset and build resources; the completed PBIX and report screenshots will be added after the report is built and checked.
