# HR Employee Attrition Dashboard (Excel)

An interactive Excel dashboard that analyzes employee attrition across 1,470 employees to help HR identify which employee segments are most at risk of leaving — built entirely in Excel with no SQL or Python.

![Dashboard Preview](screenshots/dashboard-overview.png)

## Business Problem

Employee turnover is expensive — replacing an employee typically costs 6–9 months of their salary in recruiting and training. This dashboard answers the question HR teams ask most often: **which roles, departments, and working conditions are driving attrition, and where should retention efforts be focused first?**

## Tools & Techniques Used

This project was built as a pure Excel deliverable, the kind of client-facing analysis work commonly requested at consulting and analytics firms — no external tools or scripting involved.

- **PivotTables** — attrition breakdowns by department, job role, overtime status, and satisfaction level
- **PivotCharts** — visual comparisons synced to live data
- **Slicers** — cross-filtering across all charts simultaneously (Department, Gender, Job Role, OverTime, Marital Status)
- **VLOOKUP & XLOOKUP** — decoding numeric survey codes (e.g. JobSatisfaction 1–4) into readable labels, and a standalone employee search tool that pulls a full profile by Employee ID
- **Conditional Formatting** — heatmaps on attrition rate, data bars on income comparisons, and color-coded flags on individual employee risk

## Dashboard Preview

![Filtered View](screenshots/dashboard-filtered.png)
*Dashboard filtered to the Sales department using slicers*

![Employee Search Tool](screenshots/employee-search.png)
*XLOOKUP-powered employee search — type an Employee ID to pull their full profile*

## Key Insights

Based on analysis of 1,470 employee records (overall attrition rate: **16.1%**):

- **Overtime is the single strongest attrition driver** — employees who work overtime leave at **30.5%**, nearly 3x the rate of those who don't (**10.4%**).
- **Sales Representatives have by far the highest attrition of any role**, at **39.8%** — more than double the company average. Research Director and Manager roles are the most stable, both under 5%.
- **Single employees attrite at over twice the rate of married employees** (25.5% vs 12.5%), and divorced employees are the most stable group (10.1%).
- **Frequent travel correlates strongly with leaving** — employees who travel frequently attrite at 24.9%, compared to just 8.0% for those who don't travel at all.
- **Pay and tenure both matter**: employees who left earned ~30% less on average (₹4,787 vs ₹6,833 monthly income) and had shorter tenure (5.1 vs 7.4 years).
- **Job satisfaction shows a clear gradient** — attrition drops from 22.8% at the lowest satisfaction level to 11.3% at the highest, confirming satisfaction scores as a meaningful early-warning signal.

## Repository Structure

```
hr-attrition-excel-dashboard/
├── data/
│   └── HR-Employee-Attrition.xlsx     # Full workbook (Raw Data, Lookup Tables, Pivots, Dashboard)
├── screenshots/
│   ├── dashboard-overview.png
│   ├── dashboard-filtered.png
│   └── employee-search.png
└── README.md
```

## How to Use

1. Download `data/HR-Employee-Attrition.xlsx` and open it in Excel (2019 or later, for XLOOKUP support).
2. Start on the **Dashboard** tab — use the slicers at the top to filter by Department, Gender, Job Role, OverTime, or Marital Status. All charts update together.
3. Go to the **Employee_Search** tab, type any Employee ID into the input cell, and the full employee profile populates instantly via XLOOKUP.
4. The **Lookup_Tables** and **Working_Data** tabs (hidden by default) contain the decode tables and formula layer behind the dashboard — unhide them to inspect the VLOOKUP/XLOOKUP logic directly.

## Dataset

[IBM HR Analytics Employee Attrition & Performance dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) (1,470 employee records, 35 attributes), originally published by IBM via Kaggle.

## Skills Demonstrated

`Excel` `PivotTables` `PivotCharts` `Slicers` `VLOOKUP` `XLOOKUP` `Conditional Formatting` `Dashboard Design` `Data Cleaning` `HR Analytics`

---
*Part of a data analytics portfolio. See my [other projects](#) for SQL and Python-based analysis.*
