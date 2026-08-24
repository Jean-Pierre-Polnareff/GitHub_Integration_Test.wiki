# sp_RPT_Batch_Inv_Performance_3

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Batch_Inv_Performance_3 |

---

## Description

The procedure begins by determining a reference date based on the supplied start datetime (or the current date if none is provided). It then builds a temporary list of distinct month‑key, source‑system, and client combinations that represent newly added or recently changed inventory, drawing from several dimension tables for both regular and FACS‑specific data.  

Using this list, the procedure pulls customer‑level details (such as state, list date, initial balance, and charge‑off date) into another temporary set, enriching them with summary metrics from the customer‑summary table (call volumes, connected calls, RPC counts, letter activity, payment counts and amounts, promise calls, and various month‑to‑date and cumulative fields).  

After preparing the enriched data, any existing rows in the target reporting table that match the identified month‑key, source‑system, and client combinations are removed to avoid duplication. The procedure then inserts aggregated results: it groups the enriched data by month, source system, client, customer state, charge‑off category, and balance range, computing totals for accounts, balances, call statistics, unique caller counts, payment activity, and other performance indicators.  

A separate block handles FACS‑specific inventory, joining the outstanding‑balance fact with the LU_CUSTOMER table and performing the same aggregation logic. Throughout, the procedure uses temporary tables and indexes to stage data efficiently before populating the final reporting table with a refreshed snapshot of batch‑level inventory performance.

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
    PROC["sp_RPT_Batch_Inv_Performance_3"]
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
