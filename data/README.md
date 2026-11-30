# Data

`UAE_FM_Dataset.xlsx` is the Power BI source file. It has two sheets:

- **FM_Requests**: 1,500 requests (1 Jan 2025 to 25 Nov 2026). Columns: Request ID, Request Date, Requested By, Location, Department, Issue Type, Priority, Status, Resolved Date, Emirate, Area, SLA Target Days, Resolution Days, SLA Status, Cost AED.
- **Calendar**: one row per day from 1 Jan 2025 to 31 Dec 2026 (Date, Year, Month Number, Month Name, Quarter, Year Month).

`FM_Requests.csv` is the same request data as a plain CSV.

All requester names are marked "(Sample)". The data is synthetic and for demonstration only.

`Resolved Date`, `Resolution Days` and `Cost AED` are blank for requests that are still Open or In Progress.
