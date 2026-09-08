# sp_ins_RPT_Optin_Inventory_by_Month

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_RPT_Optin_Inventory_by_Month |

---

## Description

The stored procedure builds a monthly inventory of opt‑in records for email and SMS channels, grouped by source system, client, opt‑in source, and month. It first extracts email opt‑in data from the DimCustomerEmail table, joining it with customer and balance information, and applies a set of business rules that differentiate records based on opt‑in date, source system, and opt‑in source to count valid email opt‑ins and total email records. The results are stored in a temporary table. Next, it inserts additional email opt‑in rows that come from a different customer lookup (LU_Customer) and incorporate outstanding‑balance facts and client‑stream details, again applying similar date‑ and source‑based filters.  

The procedure then gathers SMS opt‑in counts from two sources: the RadiusPhone table for active customers and the CUST_PHONE_HIST_SMS table for a separate customer set, joining each with customer, balance, and date dimensions while filtering for valid SMS opt‑ins after a specific cutoff date and excluding certain states. These counts are placed in another temporary table.  

Finally, the procedure truncates the target reporting table, performs a full outer join between the email and SMS temporary tables on source system, client, opt‑in source, and month, aggregates the opt‑in totals, and inserts the combined results into the reporting table, providing a consolidated monthly view of email and SMS opt‑in activity across the specified dimensions.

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
    PROC["sp_ins_RPT_Optin_Inventory_by_Month"]
    SRC1[("DW_MSTR_DM.dbo.CUST_PHONE_HIST_SMS")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomerEmail")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.LU_Customer")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC9[("dw_mstr_dm.dbo.DimDate")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.RPT_Optin_Inventory_by_Month")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.CUST_PHONE_HIST_SMS |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerEmail |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.LU_Customer |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.RadiusPhone |
| DW_MSTR_DM.dbo.TblClientStreams |
| dw_mstr_dm.dbo.DimDate |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.RPT_Optin_Inventory_by_Month | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
