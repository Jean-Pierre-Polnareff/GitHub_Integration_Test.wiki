# usp_RPT_Model_Performance_Sloping_RptMonth

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_Model_Performance_Sloping_RptMonth |

---

## Description

This stored procedure refreshes a reporting table that summarizes model performance over recent months by combining historical and current‑period data. It first truncates the target table to remove any existing rows. Then it builds several common‑table expressions that aggregate account, call, and payment volumes from source tables, grouping them by model, client attributes, source system, and, where applicable, score‑group bands. One expression captures total volumes over a multi‑month historic window, another isolates score‑group‑specific volumes for the same period, a third gathers the most recent three months of data at the score‑group level, and a fourth collapses that recent data to model‑level totals. Using these aggregates, the procedure computes yield indices that compare each score‑group’s performance to its segment’s overall yield, and then normalizes those indices across all score‑groups for a given model. Finally, it inserts rows into the destination table, including the model’s description, temporal identifiers, raw counts, calculated yields, the proportion of current‑month calls relative to historic totals, and a predicted call percentage derived from the normalized yield indices. The insert is filtered to include only models with sufficient recent account volume, ensuring the results are statistically meaningful. The overall effect is to provide a sloped, performance‑based view of how individual score‑groups contribute to recent model outcomes relative to their historic baselines.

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
