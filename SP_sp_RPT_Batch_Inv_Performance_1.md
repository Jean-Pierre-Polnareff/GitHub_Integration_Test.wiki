# sp_RPT_Batch_Inv_Performance_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Batch_Inv_Performance_1 |

---

## Description

The stored procedure refreshes a reporting table that summarizes batch‑level inventory performance for accounts that have been newly added or modified. It begins by defining a cutoff date (yesterday) and creates a temporary list of month‑source‑client combinations that reflect any recent changes in customer summary records, new non‑FACS inventory, or new FACS inventory. Using this list, it pulls the relevant customer details into a temporary table, joins them with summary metrics to assemble a working set of measures such as balances, call volumes, letters, payments, and various month‑to‑date aggregates. Existing rows in the target reporting table that match the same month, source system, and client are removed to avoid duplicates. The procedure then aggregates the working set by month, source system, client, customer state, charge‑off bucket, and balance range, computing totals and distinct counts for each metric, and inserts the results into the reporting table. A separate block performs an analogous aggregation for FACS‑sourced accounts, drawing data from the LU_CUSTOMER and outstanding balance fact tables, and inserts those results into the same reporting table. Finally, all temporary tables are dropped, leaving the reporting table refreshed with the latest batch performance summaries.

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
    PROC["sp_RPT_Batch_Inv_Performance_1"]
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
