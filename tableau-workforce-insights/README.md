# Workforce Insights & Retention — Tableau

**Project type:** Beginner-friendly Tableau portfolio case study  
**Status:** Dataset and build guide prepared; Tableau workbook not yet published  
**Tools:** Tableau Public / Tableau Desktop Public Edition  
**Dataset:** 120 fictional employee records

## Business objective
Explore employee retention patterns in a fictional organisation and identify where attrition is higher in this small sample.

## Business questions
- What is the overall employee attrition rate?
- Which departments have higher attrition rates?
- How does overtime relate to attrition in this sample?
- How do job satisfaction and work-life balance differ by attrition status?
- Does tenure appear related to attrition?

## Dataset
The file `data/Workforce_Insights.csv` contains 120 fictional employee records and 12 fields, including department, job role, age band, tenure, monthly income, overtime, satisfaction, work-life balance, training, business travel and attrition. It contains no real employee information.

[Download Workforce_Insights.csv](data/Workforce_Insights.csv)

## Baseline checks

| Metric | Expected value |
|---|---:|
| Employees | 120 |
| Employees who left | 24 |
| Attrition rate | 20.0% |
| Average tenure | 5.0 years |
| Average job satisfaction | 2.88 / 4 |

### Attrition by department

| Department | Headcount | Leavers | Attrition rate |
|---|---:|---:|---:|
| Sales | 41 | 11 | 26.8% |
| Operations | 28 | 6 | 21.4% |
| Technology | 37 | 6 | 16.2% |
| Human Resources | 14 | 1 | 7.1% |

### Attrition by overtime

| Overtime | Headcount | Leavers | Attrition rate |
|---|---:|---:|---:|
| Yes | 45 | 13 | 28.9% |
| No | 75 | 11 | 14.7% |

These are descriptive results from generated practice data only; they do not describe a real workforce.

## Planned Tableau dashboards

### Dashboard 1 — Workforce Overview
- KPI tiles: Headcount, Leavers, Attrition Rate and Average Tenure.
- Attrition rate by Department.
- Headcount by Department.
- Filters: Department and AgeBand.

### Dashboard 2 — Retention Drivers
- Attrition rate by Overtime.
- Average Job Satisfaction by Attrition status.
- Attrition rate by Tenure Band.
- Filters: Department, JobRole and BusinessTravel.

## Calculated fields

**Attrition Flag**
```tableau
IF [Attrition] = "Yes" THEN 1 ELSE 0 END
```

**Attrition Rate**
```tableau
SUM([Attrition Flag]) / COUNT([EmployeeID])
```

**Tenure Band**
```tableau
IF [YearsAtCompany] < 2 THEN "Under 2 years"
ELSEIF [YearsAtCompany] < 5 THEN "2-4 years"
ELSEIF [YearsAtCompany] < 10 THEN "5-9 years"
ELSE "10+ years"
END
```

## Project files
- [Dataset](data/Workforce_Insights.csv)
- [Tableau build guide](tableau/Build_Guide.md)
- [Portfolio summary](portfolio/PROJECT_SUMMARY.md)

## Next steps
1. Connect Tableau Public to the CSV.
2. Create the calculated fields.
3. Build the worksheets and dashboards described in the build guide.
4. Publish the workbook to Tableau Public.
5. Add the genuine public workbook link and screenshots here.

**Tableau Public privacy note:** Published workbooks and their data are publicly accessible. This project uses fictional data, but never publish private employer or customer data. [Tableau Public FAQ](https://help.tableau.com/current/pro/desktop/en-us/public_faq.htm).

## Data disclaimer
This is a synthetic training dataset. The small sample is designed for dashboard practice, not real HR decisions. Associations do not prove causation.
