# sp_insert_RPT_SMS_Optout_Excpt_3

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_SMS_Optout_Excpt_3 |

---

## Description

The stored procedure `sp_insert_RPT_SMS_Optout_Excpt` processes SMS opt-out exceptions by first preparing reference data, then identifying exception patterns in call logs, and finally inserting results into reporting tables. It begins by refreshing an Amex client lookup table from a linked server, enriching it with segment groups. Next, it cleans prior day's exception counts from the CRM-level table. A cartesian table is built for all source systems and exception types for the target date (defaulting to yesterday). 

The core logic processes SMS events: it filters RadiusCall records for SMS-related outcomes in the last 31 days, joins with customer and call fact data, then uses window functions to analyze sequential call patterns per customer/phone number. Three exception types are identified: (1) SMS sent >60 minutes after a prior delivered message where the recipient previously opted out via "Stop" (excluding inbound messages), (2) SMS sent 1-2 days after a delivered message (with specific exclusions for test accounts and date-sensitive service filters), and (3) SMS sent within a variable threshold (4-7 days) after a delivered message, where the threshold depends on client attributes and service names (with complex date-based conditions). 

Exceptions are aggregated by exception type, source system, and date to populate the CRM-level count table, only if SMS were sent that day. Detailed exception records are inserted into the customer-level table, avoiding duplicates by session ID. Finally, it invokes `sp_insert_RPT_SMS_Optout_detail` to handle granular opt-out details for the same period. The procedure implements business rules to flag inappropriate SMS sends post-opt-out or too frequent messages, supporting compliance monitoring.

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
    PROC["sp_insert_RPT_SMS_Optout_Excpt_3"]
    SRC1[("Amex.dbo.Amex_ClientCodes_LookupTable")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.Amex_Segment_Group")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_Excpt_Customer_level")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.dim_digital_sms_excpt")] --> PROC
    SRC5[("CLIENT_ANALYTICS.dbo.dim_digital_sms_excpt_thresholds")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("DW_STAGING.dbo.Amex_ClientCodes_LookupTable")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_Excpt_CRM_level_Count")]
    PROC --> TGT3[("client_analytics.dbo.RPT_SMS_Optout_Excpt_Customer_level")]
```

---

## Read Tables

| Table |
|-------|
| Amex.dbo.Amex_ClientCodes_LookupTable |
| CLIENT_ANALYTICS.dbo.Amex_Segment_Group |
| CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_Excpt_Customer_level |
| CLIENT_ANALYTICS.dbo.dim_digital_sms_excpt |
| CLIENT_ANALYTICS.dbo.dim_digital_sms_excpt_thresholds |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| DW_STAGING.dbo.Amex_ClientCodes_LookupTable | INSERT, TRUNCATE |
| CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_Excpt_CRM_level_Count | DELETE, INSERT |
| client_analytics.dbo.RPT_SMS_Optout_Excpt_Customer_level | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
