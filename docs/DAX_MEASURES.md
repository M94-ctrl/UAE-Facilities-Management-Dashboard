# DAX Measures

All measures live in the `Measure Table`.

```DAX
Total Requests        = COUNTROWS(FM_Requests)
Open Requests         = CALCULATE([Total Requests], FM_Requests[Status] = "Open")
In Progress Requests  = CALCULATE([Total Requests], FM_Requests[Status] = "In Progress")
Closed Requests       = CALCULATE([Total Requests], FM_Requests[Status] = "Closed")
Open + In Progress    = [Open Requests] + [In Progress Requests]
Open Request %        = DIVIDE([Open Requests], [Total Requests])
In Progress Request % = DIVIDE([In Progress Requests], [Total Requests])
Closed Request %      = DIVIDE([Closed Requests], [Total Requests])
High Priority Requests = CALCULATE([Total Requests], FM_Requests[Priority] = "High")
High Priority %       = DIVIDE([High Priority Requests], [Total Requests])
Medium Priority %     = DIVIDE(CALCULATE([Total Requests], FM_Requests[Priority] = "Medium"), [Total Requests])
SLA Breach %          = DIVIDE(CALCULATE([Total Requests], FM_Requests[SLA Status] = "Breached"), [Total Requests])
Avg Resolution Days   = AVERAGE(FM_Requests[Resolution Days])
Total Cost AED        = SUM(FM_Requests[Cost AED])
```
