# Power BI Build Guide — Cafe Sales & Profit Analysis

## Goal
Build a one-page Power BI report showing sales, profit, order volume, product categories, branch performance and payment preferences.

**Dataset:** 60 fictional transactions from 1 October to 29 November 2026.

## 1. Import the CSV
1. Download `data/Cafe_Sales.csv` to your Mac.
2. In Power BI Service, create a **new** semantic model.
3. Choose the local device/file upload option and select the CSV from your Mac.
4. Avoid choosing an RMIT OneDrive or SharePoint source.
5. Preview the data and create a semantic model named `Cafe Sales Data`.
6. Create a report from the new model.

If your import flow only offers OneDrive/SharePoint, stop and check the import method before proceeding.

## 2. Check data types

| Column | Data type |
|---|---|
| TransactionID | Text |
| TransactionDate | Date |
| Product | Text |
| Category | Text |
| Quantity | Whole number |
| UnitPrice | Decimal number |
| TotalSales | Decimal number |
| TotalCost | Decimal number |
| Profit | Decimal number |
| PaymentMethod | Text |
| OrderType | Text |
| Branch | Text |

Rename the imported table to `CafeSales` if required.

## 3. Create DAX measures
Select the `CafeSales` table and choose **New measure**. Add the formulas from `DAX_Measures.dax` one at a time.

Format:
- Total Sales, Total Profit, Total Cost and Average Order Value as currency (AUD).
- Profit Margin % as percentage with one decimal place.
- Total Orders and Units Sold as whole numbers.

## 4. Build the report
Create four Card visuals:
- Total Sales
- Total Profit
- Total Orders
- Profit Margin %

Add three charts:
- Clustered column chart: Category on X-axis, Total Sales on Y-axis.
- Bar chart: Branch on Y-axis, Total Profit on X-axis.
- Donut chart: PaymentMethod as Legend, Total Orders as Values.

Add two slicers:
- TransactionDate
- OrderType

Optional: add a table with Product, Units Sold, Total Sales and Total Profit.

## 5. Answer the business questions
1. Which category produces the most sales?
2. Which branch generates the most profit?
3. Which payment method is most commonly used?
4. What is the average order value?
5. Which products sell well and also generate strong profit?

## 6. Validate your report
Compare the cards with the expected figures in the project README. Test each slicer and confirm that all visuals respond.

## 7. Publish
Save the report as `Cafe-Sales-Analysis`. After the report is built and checked, export/download the PBIX if your Power BI licence and workspace allow it, then add the PBIX and genuine screenshots to this project folder.

## Data disclaimer
All transactions are fictional and generated for portfolio practice. Do not present them as data from a real cafe.
