# usp_RPT_Model_Performance_Sloping_RptMonth

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_RPT_Model_Performance_Sloping_RptMonth |

---

## Description

The procedure begins by clearing the target reporting table to ensure it contains only the most recent results. It then builds several common‑table expressions that aggregate transactional data from a source fact table over defined time windows. One expression summarizes total accounts, calls, and payments for each model‑client‑source combination over a multi‑month historic period. A second expression breaks those totals down by score group to capture performance within each scoring tier. Additional expressions compute the most recent three‑month snapshot, both at the detail level (by score group) and at the aggregated level (overall per model‑client‑source). Using these aggregates, the procedure calculates a yield index for each score group by comparing its historic yield to the overall historic yield for the same segment. It then sums these indices to produce a total yield index per segment. Finally, the procedure joins the current‑month detail with the historic and aggregated metrics to derive several key performance indicators: current‑month yield, historic segment yield, the proportion of current‑month calls relative to historic call volume, and a predicted call percentage that adjusts the yield index by the segment’s total yield index. Only records where the current‑month account count meets a minimum threshold are retained. The resulting rows are inserted into the reporting table, providing a monthly sloping report that compares recent model performance against longer‑term baselines across client segments, streams, and score groups.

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
    PROC["usp_RPT_Model_Performance_Sloping_RptMonth"]
    SRC1[("--CLIENT_ANALYTICS.dbo.RPT_Model_Performance_listmo")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.RPT_Model_Performance_listmo")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimModel")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Model_Performance_Sloping_RptMonth")]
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
| CLIENT_ANALYTICS.dbo.RPT_Model_Performance_Sloping_RptMonth | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
