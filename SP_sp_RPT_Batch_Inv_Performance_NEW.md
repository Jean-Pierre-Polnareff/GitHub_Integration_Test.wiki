# sp_RPT_Batch_Inv_Performance_NEW

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Batch_Inv_Performance_NEW |

---

## Description

This stored procedure refreshes a reporting table (`RPT_Batch_Inv_Performance_NEW`) with summarized account-level activity for batches identified as new or changed since the last execution. It begins by determining a cutoff date (`@in_dt`) based on the most recent `insertdate` in the target table, defaulting to a historical date if no data exists. A temporary table (`#cur`) is then populated with distinct combinations of month, source system, and client ID derived from three data sources: updated customer summary records, new non-FACS customer inventory, and new FACS customer inventory—all filtered to include only records modified after `@in_dt`.  

The procedure deletes existing rows in the target table that match the keys in `#cur` to prepare for reprocessing. It then inserts freshly aggregated data in two stages: first for non-FACS accounts, joining customer, date, source system, and customer summary tables; second for FACS accounts, using the LU_CUSTOMER and OUTSTANDING_BALANCE_FACT tables. Both insert operations calculate identical metrics: counts of accounts, balances, call activities (inbound/outbound, connected, RPC), letter distributions, payment counts and amounts (including monthly cumulative and MTD figures), promise calls, and derived classifications for charge-off status and balance ranges. Aggregations use `SUM` for numeric values and `COUNT(DISTINCT)` for unique counts, grouped by month, source system, client ID, customer state, and the computed charge-off/balance categories. The `InsertDate` column is set to the current timestamp upon insertion. This ensures the report reflects current activity for newly added or modified batch segments.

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
    PROC["sp_RPT_Batch_Inv_Performance_NEW"]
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
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Batch_Inv_Performance_NEW")]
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
| CLIENT_ANALYTICS.dbo.RPT_Batch_Inv_Performance_NEW | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
