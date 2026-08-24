# sp_RPT_Batch_Inv_Performance

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Batch_Inv_Performance |

---

## Description

This stored procedure refreshes a reporting table that summarizes batch‑level inventory performance. It begins by identifying the most recent date already processed in the target table and then builds a temporary list of dimension combinations (month, source system, and client) that have either new or updated records since that date. Any existing rows in the reporting table that match those combinations are removed to make way for refreshed data.  

Next, the procedure re‑aggregates activity for two groups of customers. For non‑FACS sources it joins customer, date, and source‑system dimensions with the customer summary fact, grouping by month, source system, client, and state to produce totals for accounts, balances, various call types (inbound, outbound, connected, RPC), letters, payments, and several rolling‑month metrics. A similar aggregation is performed for FACS‑sourced customers, using the outstanding balance fact and the LU_CUSTOMER table, with the source system hard‑coded to the FACS identifier.  

The resulting aggregated rows are inserted back into the reporting table, and the insert timestamp is set to the current date‑time. Overall, the procedure ensures that the reporting table reflects the latest batch inventory performance by deleting stale summaries and recomputing them from the underlying dimensional and fact data.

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
    PROC["sp_RPT_Batch_Inv_Performance"]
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
