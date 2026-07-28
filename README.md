# Business Intelligence Dashboard — Codiora Data Analysis Internship

## Project Overview

A complete Business Intelligence solution built using Microsoft Power BI Desktop as part of the Codiora Software House Data Analysis Internship 2026. The project transforms raw portfolio data into meaningful business insights through an interactive multi-page dashboard, advanced KPI measures, trend analysis, and a professional executive report.

## Project Features

- Interactive multi-page Power BI dashboard
- 4 interactive slicers — Category, Status, Year, Experience Level
- 7 advanced DAX measures for KPI calculations
- 10 visualizations across 2 dashboard pages
- Trend analysis from 2023 to 2025
- Executive summary with key findings and recommendations
- Full data cleaning and validation in Power Query

---

## Dataset

| Property | Value |
|---|---|
| File | portfolio_data_week2.csv |
| Total Records | 45 rows |
| Unique Projects | 16 |
| Categories | 5 |
| Technologies | 15 |
| Unique Skills | 18 |
| Years Covered | 2023, 2024, 2025 |

### Dataset Columns

| Column | Type | Description |
|---|---|---|
| Project_Name | Text | Name of the project |
| Category | Text | Web Development, AI/ML, Cybersecurity, Data Analysis, Mobile |
| Technology | Text | Technology used in the project |
| Skill | Text | Specific skill demonstrated |
| Skill_Category | Text | Data, Web, Security, AI, Mobile |
| Status | Text | Completed, In Progress, Planned |
| Experience_Level | Text | Beginner, Intermediate, Advanced |
| Duration_Months | Number | Project duration in months |
| Year_Completed | Number | 2023, 2024, or 2025 |
| Projects_Per_Year | Number | Total projects completed that year |

---

## KPI Measures (DAX)

```dax
Total Projects = DISTINCTCOUNT(portfolio_data_week2[Project_Name])

Completed Projects = CALCULATE(
    DISTINCTCOUNT(portfolio_data_week2[Project_Name]),
    portfolio_data_week2[Status] = "Completed"
)

Completion Rate = DIVIDE([Completed Projects], [Total Projects]) * 100

Total Skills = DISTINCTCOUNT(portfolio_data_week2[Skill])

Technology Usage Index = DIVIDE(
    COUNT(portfolio_data_week2[Technology]),
    DISTINCTCOUNT(portfolio_data_week2[Project_Name])
)

Avg Duration = AVERAGE(portfolio_data_week2[Duration_Months])

Avg Projects Per Year = DIVIDE(
    DISTINCTCOUNT(portfolio_data_week2[Project_Name]),
    DISTINCTCOUNT(portfolio_data_week2[Year_Completed])
)
```

---

## Key Insights

- Python is used in 12 of 16 projects — the single most critical skill in this portfolio
- Portfolio grew from 4 projects in 2023 to 8 in 2024 showing consistent annual growth
- Overall completion rate is 69% with 11 projects completed
- Web Development leads all categories with 6 projects representing 37% of the portfolio
- Data domain skills cover 40% of all unique skills
- Average project duration is 2.88 months indicating efficient delivery

---

## Business Recommendations

1. Expand AI/ML projects — only 3 currently despite being the fastest growing domain
2. Add Cloud technologies (AWS, Azure) to strengthen the Data Engineering profile
3. Complete 3 in-progress projects before starting new ones to push completion above 80%
4. Target more Advanced level projects to progress beyond the Intermediate majority
5. Diversify Mobile Development — only 3 projects in this high-demand category

---

## Data Cleaning Process

All cleaning performed in Microsoft Power Query Editor:

1. Connected to CSV source file
2. Promoted first row as headers
3. Set correct data types for all columns
4. Removed duplicate rows
5. Validated zero null values across all columns
6. Confirmed consistent values in Status, Category, and Experience_Level columns

---

## Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard creation and visualization |
| Power Query Editor | Data cleaning and transformation |
| DAX | Custom KPI measure calculations |
| Microsoft Excel | Initial data review |
| Microsoft Word | Executive report documentation |
| Microsoft PowerPoint | Presentation preparation |
| GitHub | Project repository and documentation |

---

## Project Files

| File | Description |
|---|---|
| Final_Portfolio_Dashboard.pbix | Power BI source file |
| Final_Portfolio_Dashboard.pdf | Exported dashboard PDF |
| portfolio_data_week2.csv | Raw dataset |
| Week6_Executive_Report.docx | Full business report |
| Week6_Presentation.pptx | Project presentation |
| README.md | Project documentation |

---

## Weekly Progress

| Week | Task | Status |
|---|---|---|
| Week 1 | Basic portfolio dashboard — bar, donut, pie charts | Done |
| Week 2 | Enhanced dataset, DAX measures, line chart added | Done |
| Week 3 | Data cleaning, slicers, trend analysis, executive summary | Done |
| Week 5 | Data storytelling, page navigation, two-page layout | Done |
| Week 6 | Final polish, validation, Word report, PowerPoint | Done |
| Week 8 | Final validation, presentation, documentation | Done |
| Final | Complete BI solution submission | Done |

---

## How to Use the Dashboard

### Requirements
- Microsoft Power BI Desktop (free download from microsoft.com)

### Steps
1. Download `Final_Portfolio_Dashboard.pbix`
2. Open it in Power BI Desktop
3. Use the 4 slicers on the left to filter all charts
4. Click page navigation buttons to switch between Main Dashboard and Trend Analysis
5. Click any slicer value to filter — click again to deselect

---

## Author

**Sama Gul**
Data Analysis Intern — Codiora Software House
BS Information Technology Student
GitHub: Sama4045

---

## Internship

**Organization:** Codiora Software House
**Role:** Data Analysis Intern
**Duration:** 8 Weeks
**Year:** 2026
**Tool:** Microsoft Power BI Desktop
