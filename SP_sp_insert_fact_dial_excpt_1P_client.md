# sp_insert_fact_dial_excpt_1P_client

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_1P_client |

---

## Description

The stored procedure `[dbo].[sp_insert_fact_dial_excpt_1P_client]` processes dialer exceptions for American Express 1P (first-party) clients under new rules. It begins by clearing prior exception counts for a specific date (defaulting to yesterday) from `fact_dial_excpt_CRM_level_count` for exception IDs 35, 36, 37 and source system 3. It then builds a Cartesian product of dates, source systems, and exception IDs to ensure all combinations exist for reporting. 

The procedure gathers outbound call data from `FactCustomerCall` and `RadiusCall` (filtered for Veldos client, excluding SMS-related results) over a 31-day window. This data is enriched with dimension tables (customer, employee, client, date) and lookup tables (Amex client codes, area codes, zip codes) to derive flags for specific states (NV, CT, DC) and call patterns. Temporary tables store intermediate results, including indexed structures for performance.

Key exception logic identifies: 
- **Exception 35**: Calls immediately following an RPC (Right Party Contact) on the same day. 
- **Exception 36**: Calls after a customer's first-ever Wrong Party Contact (WPC), determined by finding the earliest WPC per customer/phone number in the last 7 days and excluding calls to verified numbers. 
- **Exception 37**: Calls in DC (area code or customer state) where either a prior RPC occurred within 7 days or the fifth prior call attempt was within 7 days. 

Exception counts are aggregated daily and inserted into `fact_dial_excpt_CRM_level_count` only if calls occurred that day and the date is on/after 2026-01-01. Finally, detailed exception records (excluding duplicates) are inserted into `fact_dial_excpt` for the same date range. The procedure ensures only new, valid exceptions are recorded for reporting and compliance monitoring under the specified 1P client rules.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @end | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_1P_client"]
    SRC1[("CLIENT_ANALYTICS.dbo.AreaCodes")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.zipcodes")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC13[("dw_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Build_Amex_1P_First_Ever_WPC_Calls")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT3[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.AreaCodes |
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable |
| CLIENT_ANALYTICS.dbo.zipcodes |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |
| dw_MSTR_DM.dbo.RadiusPhone |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Build_Amex_1P_First_Ever_WPC_Calls | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
