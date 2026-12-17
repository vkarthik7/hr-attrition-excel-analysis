# HR Employee Attrition: Excel to Power BI

I first analyzed this dataset in Excel, then rebuilt it from scratch in Power BI Desktop with a proper data model, DAX measures and a four-page story. This repo holds both versions so you can see how the same analysis changed.

| Version | What it is |
|---|---|
| **Version 2: Power BI** (below) | Four-page dashboard: who leaves, why, who is at risk next, and a page that proves the numbers |
| **Version 1: Excel** (further down) | The original Excel Online dashboard, kept as the starting point |

## Version 2: Power BI dashboard

### Page 1: Who is leaving?
![Overview](screenshots/Overview.png)

237 of 1,470 employees left, a 16.1% attrition rate. Every chart title is a plain sentence that says what to notice, so a reader gets the point without reading the axes.
- **Job role:** Sales representatives leave at 39.8%, far above any other role (laboratory technicians 23.9%, human resources 23.1%). Research directors leave least (2.5%).

  <img src="screenshots/charts/overview_roles.png" alt="Attrition by job role" width="520">

- **Overtime:** 30.5% of people working overtime left, against 10.4% of those who do not.

  <img src="screenshots/charts/overview_overtime.png" alt="Attrition by overtime" width="520">

- **Age:** employees under 25 leave at 39.2%; the rate drops to about 10% between 35 and 54.

  <img src="screenshots/charts/overview_age.png" alt="Attrition by age band" width="520">

- **Pay:** 54.5% of people earning under $2K left, and the rate keeps falling as income rises (3.8% at $15K+).

  <img src="screenshots/charts/overview_income.png" alt="Attrition by income band" width="520">

- **Tenure:** 34.9% of people in their first year left, falling to 8.1% after 11 years.

  <img src="screenshots/charts/overview_tenure.png" alt="Attrition by tenure" width="520">

- **Department:** Sales loses 20.6% of its people, Human Resources 19.0%, Research & Development 13.8%.

  <img src="screenshots/charts/overview_department.png" alt="Attrition by department" width="520">

- **KPI cards:** employees, leavers, attrition rate and the average monthly income of leavers ($4,787).

  <img src="screenshots/charts/overview_kpis.png" alt="KPI cards" width="520">


### Page 2: Why are they leaving?
![Drivers](screenshots/Drivers.png)

- **Five job conditions compared:** attrition with and without overtime (30.5% vs 10.4%), two years or less at the company (29.8% vs 12.0%), income under $3,000 (28.6% vs 11.5%), frequent travel (24.9% vs 14.1%) and no stock options (24.4% vs 9.9%).

  <img src="screenshots/charts/drivers_factors.png" alt="Attrition with and without each factor" width="520">

- **Where factors combine:** a heatmap of job role by overtime shows sales representatives who work overtime leave at 66.7%.

  <img src="screenshots/charts/drivers_heatmap.png" alt="Job role by overtime heatmap" width="520">

- **Survey scores:** for environment satisfaction, job involvement, job satisfaction and work-life balance, the lowest score has the highest attrition every time (25.4%, 33.7%, 22.8% and 31.3%).

  <img src="screenshots/charts/drivers_survey.png" alt="Attrition by survey score" width="520">

- **Pay curve:** attrition drops quickly as income rises, from 54.5% under $2K to single digits around $5-6K.

  <img src="screenshots/charts/drivers_income.png" alt="Attrition by income band" width="520">

- **Colors with a job:** amber marks the group to look at, gray is the comparison.

### Page 3: Who is at risk next?
![Risk](screenshots/Risk.png)

A simple risk score counts how many of the five conditions apply to a person. Three or more is high risk.
- **130 current employees (10.5%)** are high risk. Historically 46.7% of people with that profile left, and 114 of the 237 leavers were flagged.

  <img src="screenshots/charts/risk_kpis.png" alt="Risk KPI cards" width="520">

- **The score works:** attrition climbs from 4.9% at zero factors to 7.0%, 19.0%, 39.6%, 69.8% and 88.9% at five.

  <img src="screenshots/charts/risk_factors.png" alt="Attrition by number of risk factors" width="520">

- **Where the risk sits:** research scientists (52) and laboratory technicians (30) make up most of the high-risk group, then sales representatives (16).

  <img src="screenshots/charts/risk_roles.png" alt="High-risk employees by role" width="520">

- **Watchlist table:** lists each high-risk person by role, department, monthly income, risk factors and employee ID, so HR can act on the number.

  <img src="screenshots/charts/risk_watchlist.png" alt="Watchlist table" width="520">


### Page 4: Can you trust these numbers?
![Checks](screenshots/Checks.png)

Twelve data checks computed inside the model. All 12 pass.
- **Data quality:** unique employee IDs, no missing monthly income, attrition is always Yes or No, income above zero.
- **Totals add up:** current plus left equals all employees (1,233 + 237 = 1,470), and high plus other risk groups equal all leavers (114 + 123 = 237).
- **Matches Excel:** employee count (1,470), leavers (237), attrition rate (16%) and average monthly income ($6,503) agree with my original Excel dashboard.

  <img src="screenshots/charts/checks_table.png" alt="The 12 data checks" width="520">


### Key findings
1. Overtime is the strongest single driver: leavers are nearly three times as likely to have worked it.
2. Early career and low pay compound: people under 25, in their first year, or earning under $2K leave at the highest rates.
3. Sales representatives are the highest-risk role, and 66.7% of those working overtime left.
4. Risk is cumulative: each extra job condition raises attrition sharply, up to 88.9% at five.
5. 130 people are still here with 3 or more risk factors, which is where retention effort pays off.

### What I would recommend
- **Review overtime**, especially in Sales, by redistributing workload or compensating it.
- **Look at pay for the lowest income band** (under $2K to $3K), where attrition is highest.
- **Support new hires** in their first two years with mentoring and check-ins.
- **Use the watchlist** for early conversations with the 130 high-risk employees.

### What changed from the Excel version
- **Story over charts:** four pages with one question each, instead of one crowded sheet.
- **Real slicers:** Department, Job level and Gender slicers on every page. Excel Online could not do this well.
- **Titles that say the finding:** plain-language sentences on every chart, plus a summary sentence under each heading that recalculates when a filter changes.
- **A data model, not a worksheet:** Power Query cleans the source once, and the report reads from it.
- **Richer risk logic:** five risk factors instead of overtime plus salary, tested against real outcomes.
- **Proof built in:** the Checks page reconciles Power BI against Excel.

### How it is built
- **Power Query (M):** reads the Excel sheet, drops constant columns, renames fields and adds helper columns (tenure, age and income bands, five risk flags, risk group).
- **DAX:** 63 measures for rates, shares, titles, summaries and conditional colors, plus four small lookup tables for the risk factors, survey questions and data checks.
- **Design:** custom theme (dark rail, amber for emphasis, gray for context), 1440 x 810 canvas.
- **Files:** `HR Attrition Dashboard.pbix` (open in Power BI Desktop).

### Data
IBM HR Analytics Employee Attrition & Performance sample dataset (Kaggle): 1,470 fictional employees. Nothing here comes from a real company.

---

# Version 1: Excel dashboard


## Overview
I analyzed IBM's HR Employee Attrition dataset using Excel to understand why employees leave companies and identify the key risk factors driving attrition. The project involved cleaning the raw data, engineering new features, building pivot tables, and creating an interactive dashboard to communicate findings clearly.

## Dashboard Preview
![HR Attrition Dashboard](screenshots/excel_dashboard.png)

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
