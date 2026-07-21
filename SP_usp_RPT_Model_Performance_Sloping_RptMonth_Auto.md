# usp_RPT_Model_Performance_Sloping_RptMonth_Auto

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_Model_Performance_Sloping_RptMonth_Auto |

---

## Description

The stored procedure refreshes a reporting table that captures model performance trends over recent months. It begins by clearing the target table to ensure only the latest calculations are stored. The logic then builds several intermediate result sets using common table expressions. First, it aggregates account‑level activity—such as counts of accounts, calls, and payments—and computes a yield (payments per account) for each model, client segment, stream, parent, client, and source system across a historical window. A second set breaks the same historical data down by score group to yield‑adjusted metrics. Third, it captures the most recent three months of data, again grouped by the same dimensional attributes plus the reporting month and score group, and calculates current‑period yields and call proportions. Additional aggregations sum yields across score groups to produce totals needed for indexing. Finally, the procedure joins these intermediate results to derive key performance indicators: current‑month yield, historic segment yield, percentage of current‑month calls, and a predicted call percentage that adjusts the yield index by the total yield index. The derived values, along with the underlying dimensions, are inserted into the destination table for downstream reporting and analysis. The entire process runs with locking hints to minimize impact on source tables.

---

## Parameters

_No parameters._

---

## Declared Variables

_No declared variables._

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_RPT_Model_Performance_Sloping_RptMonth_Auto"]
    SRC1[("--CLIENT_ANALYTICS.dbo.RPT_Model_Performance_listmo")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.RPT_Model_Performance_listmo")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimModel")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Model_Performance_Sloping_RptMonth_Auto")]
```

---

## Read Tables

| Table |
|-------|
| --CLIENT_ANALYTICS.dbo.RPT_Model_Performance_listmo |
| CLIENT_ANALYTICS.dbo.RPT_Model_Performance_listmo |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimModel |
| DW_MSTR_DM.dbo.DimSourceSystem |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Model_Performance_Sloping_RptMonth_Auto | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
