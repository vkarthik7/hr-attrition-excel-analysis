# HR Employee Attrition Analysis (Excel Dashboard)

## Overview
I analyzed IBM's HR Employee Attrition dataset using Excel to understand why employees leave companies and identify the key risk factors driving attrition. The project involved cleaning the raw data, engineering new features, building pivot tables, and creating an interactive dashboard to communicate findings clearly.

## Dashboard Preview
![HR Attrition Dashboard](dashboard_picture.png)

## Tools Used
- Microsoft Excel Online (free version — no desktop license)
- Excel Pivot Tables
- Excel Charts and Dashboard

> **Note:** This project was built entirely using Excel Online due to not having a desktop license. I'm aware the dashboard could look more visually polished with the full desktop version — features like slicers, advanced chart formatting, and precise alignment tools were either unavailable or limited in the online version. Despite these constraints, I did my best to build a clean, readable dashboard that clearly communicates the key findings. The analysis, formulas, and insights are all my own work.

## Dataset
- **Source:** IBM HR Analytics Employee Attrition & Performance (Kaggle)
- **Size:** 1,470 employees, 35 columns
- **Topic:** Employee demographics, job roles, salary, satisfaction scores, and attrition status

## Project Structure
| File | Description |
|------|-------------|
| `HR_Attrition_Dashboard.xlsx` | Full workbook — cleaning, pivot tables, and dashboard |

### Sheets inside the workbook:
| Sheet | Purpose |
|-------|---------|
| `Employee table` | Original raw data — preserved untouched |
| `Worksheet` | Cleaned and feature engineered data |
| `Pivot Table` | All pivot tables used for analysis |
| `Dashboard` | Final visual dashboard with KPIs and charts |

## Data Cleaning Steps
1. Removed duplicate rows
2. Standardized `BusinessTravel` values — removed underscores for cleaner labels
3. Removed useless columns — `EmployeeCount`, `Over18`, `StandardHours` (same value in every row)
4. Renamed headers — added spaces for readability (e.g. `MonthlyIncome` → `Monthly Income`)

## Feature Engineering
I created 3 new columns using Excel formulas to make the analysis more meaningful:

**Experience Level** — categorized employees by age using nested IF:
```excel
=IF(A2<30,"Junior",IF(A2<50,"Mid Level","Senior"))
```

**Salary Level** — categorized Monthly Income into bands:
```excel
=IF(T2<5000,"Low",IF(T2<12000,"Medium","High"))
```

**Attrition Risk** — combined Overtime and Salary using AND() logic:
```excel
=IF(AND(W2="Yes",T2<8000),"High Risk",IF(AND(W2="Yes",T2>=8000),"Medium Risk","Low Risk"))
```

## Dashboard KPIs
| Metric | Value |
|--------|-------|
| Total Employees | 1,470 |
| Total Left | 237 |
| Overall Attrition Rate | 16% |
| Avg Monthly Income | $6,503 |

## Key Findings

### By Department
- Research & Development has the most High Risk employees — 152 out of 961
- Sales has a disproportionately high Medium Risk group
- Human Resources is the smallest department with only 63 employees

### By Experience Level
- **Junior employees leave at 28%** — nearly double the company average of 16%
- Mid Level attrition rate is 13% — well below average
- Senior attrition rate is 13% — most stable group

### By Salary Level
- **Low salary employees leave at 22%** — the highest attrition rate
- Medium salary employees leave at 12%
- **High salary employees leave at only 6%** — almost nobody leaves when well compensated
- Clear pattern — the lower the pay, the higher the attrition

### By Overtime
- **Employees working overtime leave at 31%** — 3x the rate of those who don't
- Employees without overtime leave at just 10%
- Overtime is the single strongest predictor of attrition in this dataset

## Business Recommendations
Based on my analysis, I would recommend HR focus on three areas:

1. **Raise entry level salaries** — Junior employees on low salaries are leaving at 28%. A targeted pay review for this group could significantly reduce turnover costs.

2. **Review overtime policies** — Employees working overtime leave at 3x the rate of others. Either compensate overtime workers better or redistribute workload to reduce burnout.

3. **Build Junior retention programs** — The first few years are the highest risk window. Mentorship programs, clearer career paths, and regular check-ins could improve early career retention.

## What I Learned
- How to engineer new features from existing data using nested IF and AND() formulas
- Building a structured data cleaning workflow in Excel
- Using pivot tables to answer specific business questions
- Designing a dashboard that tells a clear business story
- How to translate data findings into actionable business recommendations
