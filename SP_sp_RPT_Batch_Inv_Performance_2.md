# sp_RPT_Batch_Inv_Performance_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Batch_Inv_Performance_2 |

---

## Description

The stored procedure refreshes a reporting table that summarizes batch‑level inventory performance for accounts that have been newly added or recently modified. It first determines a cutoff date (the prior day) to identify recent changes across several dimension tables, combining new or updated customer summary records, new non‑FACS inventory, and new FACS inventory into a temporary set of distinct month‑source‑client combinations. Using this set, it builds two temporary tables: one holding customer‑level attributes such as state, list date, charge‑off date, and initial balance, and another enriching those records with activity metrics from the customer summary table (call volumes, connected calls, RPCs, letters, payments, fee amounts, and cumulative monthly payment totals). The procedure then removes any existing rows in the target reporting table that match the newly identified month‑source‑client keys to avoid duplicates. It inserts aggregated performance data for non‑FACS accounts, grouping by month, source system, client, state, charge‑off age bands, and balance ranges, computing sums and distinct counts for each metric. A similar aggregation is performed for FACS‑specific accounts, drawing from the LU_CUSTOMER and outstanding balance fact tables and joining back to the summary data. Finally, the temporary tables are dropped, leaving the reporting table populated with the latest performance summary for the processed batches.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @in_dt | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_RPT_Batch_Inv_Performance_2"]
    SRC1[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.dimcustomersummary")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.dimdate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.dimsourcesystem")] --> PROC
    SRC9[("dw_mstr_dm.dbo.DimCustomer")] --> PROC
    SRC10[("dw_mstr_dm.dbo.dimcustomer")] --> PROC
    SRC11[("dw_mstr_dm.dbo.dimcustomersummary")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Batch_Inv_Performance")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.dimcustomersummary |
| DW_MSTR_DM.dbo.dimdate |
| DW_MSTR_DM.dbo.dimsourcesystem |
| dw_mstr_dm.dbo.DimCustomer |
| dw_mstr_dm.dbo.dimcustomer |
| dw_mstr_dm.dbo.dimcustomersummary |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Batch_Inv_Performance | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
