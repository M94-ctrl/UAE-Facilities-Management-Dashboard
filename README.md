# UAE Facilities Management Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-14%20measures-0f6b4f)
![Data](https://img.shields.io/badge/Data-1%2C500%20requests-2f7a52)
![License](https://img.shields.io/badge/License-MIT-green)

An interactive 5-page Power BI dashboard that tracks facilities-management (FM) service requests across the UAE. It covers request volume, SLA performance, resolution time and maintenance cost by department, issue type, emirate and month.

> The dataset is synthetic (requester names are marked "Sample"). The project demonstrates the analysis and dashboard design, not real company performance.

## Dashboard preview

### Overview
![Overview](screenshots/01_overview.png)

### Department Analysis
![Department Analysis](screenshots/02_department_analysis.png)

### Issue Analysis
![Issue Analysis](screenshots/03_issue_analysis.png)

### Location Analysis
![Location Analysis](screenshots/04_location_analysis.png)

### Monthly Trends
![Monthly Trends](screenshots/05_monthly_trends.png)

## Business questions answered

- How many requests are open, in progress or closed, and how urgent are they?
- Which departments and issue types drive volume, cost and SLA breaches?
- Which emirates and site types are slowest to resolve requests?
- How do volume, cost and SLA performance change month to month?

## Key insights

| # | Insight |
|---|---|
| 1 | **1,500 requests**, **34.3% SLA breach**, **4.6 days** average resolution, **AED 1.15M** total cost. |
| 2 | **95% of unresolved requests (254 of 267) are already in SLA breach.** The backlog is old, with a median age of about 8 months. |
| 3 | **HVAC is 28% of volume but 50% of cost** (AED 571k, about AED 1,689 per job). Plumbing adds 21%. |
| 4 | **Low-priority jobs breach SLAs the most** (39%), and they run closest to their 10-day target (8.4 days on average). |
| 5 | **Cleaning has the highest breach rate (38.1%)**; Water Leak has the lowest (30.2%). |
| 6 | **Dubai and Abu Dhabi make up 65% of requests**; Umm Al Quwain, Sharjah and Ras Al Khaimah have the highest breach rates (36–38%). |
| 7 | **Demand peaks in summer** (Jul–Aug 2025, Jun and Sep 2026), and **June 2026 cost (AED 95k)** was almost double a normal month. |
| 8 | The **Oct–Nov 2026 breach spike (63%, 48%)** is a data-maturity effect: recent requests are mostly unclosed, so they count as breached and have no cost yet. |

Full analysis and recommendations: [docs/INSIGHTS.md](docs/INSIGHTS.md)

## Data model

```
Calendar (Date) 1 ──────< FM_Requests (Request Date)
```

- **Source:** `data/UAE_FM_Dataset.xlsx` (sheets `Calendar` and `FM_Requests`)
- **Relationship:** one-to-many, `Calendar[Date]` to `FM_Requests[Request Date]`, single direction
- **Measures:** 14 DAX measures in a dedicated Measure Table (see [docs/DAX_MEASURES.md](docs/DAX_MEASURES.md))

## Dashboard pages

| Page | What it shows |
|---|---|
| Overview | KPI cards, status mix, priority mix, requests by department, high-priority requests by emirate |
| Department Analysis | Requests, SLA breach % and cost by department, with a summary table |
| Issue Analysis | Requests, SLA breach % and cost by issue type, with a summary table |
| Location Analysis | Requests by emirate and site type, SLA breach % by emirate, with a summary table |
| Monthly Trends | Requests, SLA breach % and cost by month |

All pages share seven slicers: Year, Month, Emirate, Department, Issue Type, Location and Priority.

## Repository structure

```
uae-fm-dashboard/
├── powerbi/FM_Dashboard.pbix
├── data/
│   ├── UAE_FM_Dataset.xlsx
│   ├── FM_Requests.csv
│   └── README.md
├── screenshots/          # one image per dashboard page
├── docs/
│   ├── INSIGHTS.md
│   └── DAX_MEASURES.md
├── LICENSE
└── README.md
```

## How to open it

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `powerbi/FM_Dashboard.pbix`.
3. If you see a data-source error, go to **Home → Transform data → Data source settings**, change the path to your local copy of `data/UAE_FM_Dataset.xlsx`, then click **Refresh**.

## Skills demonstrated

Power Query data loading, star-schema modelling with a date table, DAX measures, KPI card and slicer design, page navigation buttons, and business storytelling with data.

## Possible next steps

- Split "SLA Breach %" into *breached on closure* and *overdue (still open)*.
- Add backlog-age and cost-per-request measures.
- Mark `Calendar` as a date table and turn off auto date/time.
- Replace the local file path with a Power BI parameter.
