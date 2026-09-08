# rpt_pull_client_envision_disputes_monthly_ClientID

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | rpt_pull_client_envision_disputes_monthly_ClientID |

---

## Description

The stored procedure maintains a monthly summary of client‑level envision dispute counts. It first determines the most recent month already present in the reporting table and derives a date window that spans from that month up to the first day of the current month. If the reporting table lags behind this window, the procedure generates rows for each missing month by left‑joining a series of generated month dates with aggregated dispute data pulled from the source customer and client tables. The source data are filtered to include only customers belonging to a specific client stream and whose status indicates a dispute, and the counts are grouped by the month derived from each customer’s update date and the client identifier. When the reporting table is already current for the latest month, the procedure instead updates the dispute count for that month by replacing the existing value with the freshly computed count from the source data. After the data manipulation steps, the script grants view definition, execute, and alter permissions on the procedure to several domain accounts, allowing them to inspect, run, and modify the object as needed. This ensures the reporting table stays synchronized with the underlying dispute records while providing controlled access to the logic.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @dMonth | DATE |
| @dStart | DATE |
| @dEnd | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["rpt_pull_client_envision_disputes_monthly_ClientID"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("master..spt_values")] --> PROC
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| master..spt_values |

---

## Write Tables

_No write tables._

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
