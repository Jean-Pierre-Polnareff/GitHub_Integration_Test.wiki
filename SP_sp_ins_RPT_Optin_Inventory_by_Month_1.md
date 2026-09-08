# sp_ins_RPT_Optin_Inventory_by_Month_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_RPT_Optin_Inventory_by_Month_1 |

---

## Description

This stored procedure builds a monthly inventory of opt‑in records for email and SMS communications, consolidating data from several source tables into the reporting table client_analytics.dbo.RPT_Optin_Inventory_by_Month. It first creates a temporary table #cen_em by aggregating email opt‑ins from DimCustomerEmail, joining to DimCustomer (or LU_Customer for key source system 4) and applying filters that exclude cancelled or deactivated accounts, ignore balances in NY/DC, and enforce date‑specific logic: for opt‑in dates on or before 2021‑11‑29 it counts records with EmailStatus='Y' and positive current balance, while for later dates it adds additional conditions based on KeySourceSystem and OptSource values. A second insert adds analogous email opt‑ins from the LU_Customer and OUTSTANDING_BALANCE_FACT tables with slightly different balance and parent‑source criteria. Next, it populates #cen_sms with monthly SMS opt‑in counts from RadiusPhone and CUST_PHONE_HIST_SMS, again filtering for active status, positive balances, exclusion of NY/DC, and dates after 2021‑11‑29. Finally, it truncates the target reporting table and inserts a combined result set, performing a full outer join between the email and SMS temporary tables on key source system, client ID, opt‑in month, and opt‑in source, summing the respective opt‑in counts to produce the final monthly inventory.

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
    PROC["sp_ins_RPT_Optin_Inventory_by_Month_1"]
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
