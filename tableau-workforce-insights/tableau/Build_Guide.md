# Tableau Build Guide — Workforce Insights

## Connect the dataset
1. Download `data/Workforce_Insights.csv`.
2. Open Tableau Public or Tableau Desktop.
3. Choose **Text file** and select the CSV.
4. Confirm the preview shows 120 rows and 12 fields.
5. Check that YearsAtCompany, MonthlyIncomeAUD, JobSatisfaction, WorkLifeBalance and TrainingHoursLastYear are numeric.

## Create calculated fields
In the Data pane, right-click and choose **Create Calculated Field**.

### Attrition Flag
```tableau
IF [Attrition] = "Yes" THEN 1 ELSE 0 END
```

### Attrition Rate
```tableau
SUM([Attrition Flag]) / COUNT([EmployeeID])
```
Format as Percentage.

### Tenure Band
```tableau
IF [YearsAtCompany] < 2 THEN "Under 2 years"
ELSEIF [YearsAtCompany] < 5 THEN "2-4 years"
ELSEIF [YearsAtCompany] < 10 THEN "5-9 years"
ELSE "10+ years"
END
```

## Build worksheets
1. **Attrition by Department:** Department on Rows; Attrition Rate on Columns; sort descending.
2. **Headcount by Department:** Department on Rows; EmployeeID on Columns using Count.
3. **Attrition by Overtime:** Overtime on Columns; Attrition Rate on Rows.
4. **Satisfaction by Attrition:** Attrition on Columns; JobSatisfaction on Rows using Average.
5. **Attrition by Tenure Band:** Tenure Band on Rows; Attrition Rate on Columns.

## Assemble and publish
1. Create a dashboard titled **Workforce Insights & Retention**.
2. Put KPI tiles along the top: Headcount, Leavers, Attrition Rate and Average Tenure.
3. Place Attrition by Department and Attrition by Overtime in the middle.
4. Place Satisfaction by Attrition and Headcount by Department at the bottom.
5. Add Department and AgeBand filters.
6. Save and publish to Tableau Public.
7. Add the public workbook URL and genuine screenshots to the README.

## Interpretation
Use careful language such as "in this sample" and "is associated with". The dataset is synthetic and small; it cannot establish causal relationships or support real HR decisions.
