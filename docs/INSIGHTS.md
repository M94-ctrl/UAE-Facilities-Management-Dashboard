# FM Dashboard: Facilities Management Insights (UAE)

A Power BI dashboard analysing **1,500 facilities-management (FM) requests** raised between **1 Jan 2025 and 25 Nov 2026** across 7 emirates, 19 areas, 4 site types and 5 departments. All requester names in the dataset are labelled "(Sample)", so the data is synthetic or demo data. Treat the findings as a demonstration of the analysis, not as real operational conclusions.

## Dashboard overview

| Page | Purpose | Key visuals |
|---|---|---|
| **Overview** | Headline health of the service desk | Total Requests, Open / In Progress / Closed %, High and Medium Priority %, requests by Department, High-Priority treemap by Emirate, status gauge |
| **Department Analysis** | Workload, cost and SLA by trade | Requests, Cost and SLA Breach % by Department, summary table |
| **Issue Analysis** | Which problem types drive volume and cost | Requests, Cost and SLA Breach % by Issue Type, summary table |
| **Monthly Trends** | Time series | Requests, Cost AED and SLA Breach % by Year-Month |
| **Location Analysis** | Geography and site type | Requests by Emirate and Location, SLA Breach % by Emirate, summary table |

All pages share the same slicers: Year, Month, Emirate, Location, Department, Issue Type and Priority.

## Headline numbers

| KPI | Value |
|---|---|
| Total requests | **1,500** |
| Closed / In Progress / Open | 1,233 (82.2%) / 161 (10.7%) / 106 (7.1%) |
| High / Medium / Low priority | 32.5% / 33.5% / 34.0% |
| SLA breach rate | **34.3%** (515 requests) |
| Average resolution time (closed requests) | **4.6 days** |
| Total cost (closed requests) | **AED 1.15M** (average AED 932 per job) |

## Key insights

### 1. The unresolved backlog is almost entirely in SLA breach
- 267 requests are still Open or In Progress. **254 of them (95%) are already breached.**
- By contrast, only 21% of closed requests breached their SLA.
- The backlog is old. Its median age is about 8 months and 186 requests are older than 90 days. The oldest items date back to January 2025.
- **Action:** run a one-off clean-up of the aged tickets, or close or re-baseline them. They inflate the breach KPI and probably represent forgotten work.

### 2. The October and November 2026 "SLA spike" is mostly a data-maturity effect
- Breach % jumps to **63% in Oct 2026** and 48% in Nov 2026, against a typical 25–40%.
- Cost AED collapses in the same months (about AED 17k and 10k, against AED 45–70k).
- Most of the recent requests are not closed yet. Only 35 of the 104 requests from Oct–Nov are Closed, and cost is only recorded on closure.
- **Action:** add a "closed-only" or "age at least 30 days" filter to the Monthly Trends page so that recent months are not read as a deterioration. Calling it an apparent trend break would be safer than saying performance has dropped.

### 3. HVAC and Cooling drive most of the money
- HVAC is **28% of request volume but 50% of cost** (AED 571k).
- Plumbing is next at 21% of cost (AED 242k).
- Average cost per job: **HVAC AED 1,689, Plumbing AED 1,147, Security AED 818, Electrical AED 430, Housekeeping AED 305.**
- Housekeeping is the third largest department by volume (313 requests) but only 7% of cost.
- **Action:** HVAC preventive maintenance has the best cost-avoidance potential. A 10% reduction in HVAC reactive jobs would save about AED 57k, roughly three-quarters of Housekeeping's total spend (AED 76k).

### 4. Low-priority work breaches SLAs the most
| Priority | SLA target | Avg actual | Breach rate (all requests) | Breach rate (closed only) |
|---|---|---|---|---|
| High | 2 days | 1.5 days | 28.5% | 15.6% |
| Medium | 5 days | 3.8 days | 34.8% | 20.3% |
| Low | 10 days | 8.4 days | **39.4%** | **27.5%** |

- Crews prioritise urgent work correctly, but **Low-priority jobs run closest to their SLA limit** (8.4 of 10 days) and breach the most.
- **Action:** a daily "about to breach" list for Low-priority tickets, or a lower-effort fast lane for them.

### 5. Department and issue type are almost the same dimension
- Each department handles one dominant issue: HVAC handles Cooling (96% of its volume), Electrical handles Lighting (96%), Housekeeping handles Cleaning (95%), Plumbing handles Water Leak (94%) and Security handles Safety (96%).
- The Department and Issue Type pages therefore show nearly identical patterns. Consider merging them or adding sub-categories, such as AC type or fault code, to make the Issue page add information.

### 6. Cleaning has the worst SLA performance, Water Leak the best
- Cleaning (Housekeeping): **38.1% breach** and the slowest closures at 5.1 days.
- Water Leak (Plumbing): **30.2% breach**, the lowest.
- Department breach rates are tightly clustered (31.5–36.1%). No department is a clear outlier, so the problem is probably process-wide rather than team-specific.

### 7. Geography: Dubai and Abu Dhabi carry the load, the smaller emirates breach more
- Dubai (564 requests) and Abu Dhabi (419) make up **65% of all requests**.
- Breach rate is highest in **Umm Al Quwain (37.5%), Sharjah (37.3%) and Ras Al Khaimah (36.3%)**, and lowest in Dubai (32.4%) and Fujairah (31.5%).
- Sharjah and Umm Al Quwain also have the slowest average resolution time (about 5.1 days, against 4.1–4.6 days elsewhere). Those emirates may need local technician coverage.
- Dubai has the largest absolute backlog (103 open or in progress requests). The Regional Office and Warehouse sites have the highest breach rate by site type, at 36.6% each.
- The differences between emirates are small, so check the sample sizes before acting. UAQ has only 56 requests.
- Top areas by volume: Business Bay (153), Jebel Ali (150) and Al Quoz (145).

### 8. Seasonality and spikes
- Request volume peaked in **Jul–Aug 2025 (about 85/month)** and in **Jun and Sep 2026 (about 86 and 85)**. The summer peaks line up with cooling demand.
- **June 2026 cost was an outlier at AED 95k**, almost double the usual monthly cost. HVAC accounts for AED 58k of it and Plumbing AED 23k.
- The single most expensive job is an HVAC job from Aug 2025 (AED 8,390).
- 2026 has 702 requests against 798 in 2025, but 2026 only covers 11 months. Per month the drop is about 4% (64 vs 67), so there is no clear decline.

## Data model

```
Calendar (Date, Year, Month Number, Month Name, Quarter, Year Month)
    │ 1 : many (Date → Request Date, single direction)
    ▼
FM_Requests (Request ID, Request Date, Requested By, Location, Department,
             Issue Type, Priority, Status, Resolved Date, Emirate, Area,
             SLA Target Days, Resolution Days, SLA Status, Cost AED)
```

- Source: `UAE_FM_Dataset.xlsx` (sheets `Calendar` and `FM_Requests`), loaded with Power Query.
- Calendar covers 1 Jan 2025 to 31 Dec 2026 (730 days), so every request date matches a calendar row.
- A `Measure Table` holds all DAX measures.

### DAX measures

| Measure | Definition |
|---|---|
| Total Requests | `COUNTROWS(FM_Requests)` |
| Open / In Progress / Closed Requests | `CALCULATE([Total Requests], FM_Requests[Status] = "…")` |
| Open + In Progress | `[Open Requests] + [In Progress Requests]` |
| Open / In Progress / Closed % | `DIVIDE([… Requests], [Total Requests])` |
| High Priority Requests / % | Count and share with `Priority = "High"` |
| Medium Priority % | Share with `Priority = "Medium"` |
| SLA Breach % | `DIVIDE(CALCULATE([Total Requests], SLA Status = "Breached"), [Total Requests])` |
| Avg Resolution Days | `AVERAGE(FM_Requests[Resolution Days])` |
| Total Cost AED | `SUM(FM_Requests[Cost AED])` |

## Data-quality notes and suggested improvements

1. **Cost and Resolution Days are blank for all 267 unresolved requests.** Cost AED and Avg Resolution Days only describe closed work. Label the cards "closed requests only", or add an estimated cost for open jobs.
2. **SLA Breach % mixes two things.** Unresolved requests are counted as "Breached" in 254 cases, and 13 are "Pending". Splitting it into "Breached on closure" and "Overdue (still open)" would give a cleaner picture.
3. **Hard-coded local file path.** Power Query points to `C:\Users\…\Desktop\FM Dashbaord\UAE_FM_Dataset.xlsx`. Use a parameter or a relative or shared path so that others can refresh the report.
4. **Auto date/time tables.** Three `LocalDateTable_*` tables are present. Turn off auto date/time, because the `Calendar` table already does the job and the extra tables bloat the model.
5. **Calendar table is not marked as a date table**, and it has no `Month Number` sort-order guidance. Mark it as a date table and sort `Month Name` by `Month Number`.
6. **Suggested extra measures:** SLA compliance % (1 − breach), cost per request, backlog age, and month-over-month and year-over-year change.
7. **Folder name typo** ("FM Dashbaord"). Worth fixing before publishing the repository.

## Suggested repository layout

```
fm-dashboard/
├── FM_Dashboard.pbix
├── data/UAE_FM_Dataset.xlsx
├── docs/INSIGHTS.md          ← this file
└── screenshots/              ← export each page as PNG
```

> Tip: add a screenshot of each page near the top of your `README.md`. Pairing the visuals with these insights makes the repository much stronger for a portfolio.
