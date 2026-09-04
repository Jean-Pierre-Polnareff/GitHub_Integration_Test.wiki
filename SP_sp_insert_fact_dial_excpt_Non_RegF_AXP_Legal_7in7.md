# sp_insert_fact_dial_excpt_Non_RegF_AXP_Legal_7in7

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_Non_RegF_AXP_Legal_7in7 |

---

## Description

This stored procedure identifies and inserts dialer exceptions for AXP Legal clients (specifically Amex Non-RegF) based on a 7-attempts-per-7-sliding-day rule. It processes call data for a specified date range (defaulting to yesterday) to detect violations where a customer receives more than 7 outbound calls within any 7-day window. The procedure begins by clearing prior exception records for the target date and source system. It then builds temporary datasets: filtering relevant outbound calls from the fact table, enriching them with customer and client details to isolate Amex Legal segment calls, and further refining with radius call data to exclude non-voice interactions (SMS/HTI) and focus on specific call centers. Using window functions, it checks each call against the 7th prior call for the same customer to determine if the time span violates the 7-in-7 rule. Exception details are captured, including call metadata and customer/client attributes. The procedure aggregates daily exception counts per source system and exception type, ensuring zero counts are recorded for days with calls but no exceptions. Finally, it inserts new exception records into the fact table while avoiding duplicates. The overall purpose is to maintain accurate tracking of regulatory dialing compliance violations for reporting and monitoring.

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
    PROC["sp_insert_fact_dial_excpt_Non_RegF_AXP_Legal_7in7"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimCustomerProduct")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerProduct |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
