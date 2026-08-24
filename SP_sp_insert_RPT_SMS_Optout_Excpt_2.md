# sp_insert_RPT_SMS_Optout_Excpt_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_SMS_Optout_Excpt_2 |

---

## Description

The stored procedure processes SMS opt-out exceptions by first updating an Amex client code lookup table with segment classifications. It then prepares temporary tables to analyze SMS call data from the RadiusCall fact table, filtering for SMS-related activities over a 31-day window. The procedure identifies three types of exceptions: (1) SMS sent after a consumer requested to stop texts (with a 60-minute gap and delivery confirmation), (2) SMS sent within 1-2 days of a previous delivered SMS (excluding specific services and test accounts), and (3) SMS sent within a variable threshold (4-7 days based on client attributes) of a prior delivered SMS. Exception counts are aggregated by source system, exception type, and date for CRM-level reporting, while detailed exception records are inserted at the customer level if not already present. The procedure concludes by invoking another stored procedure to handle detailed SMS opt-out logging for the same period. Throughout, it excludes certain test accounts, applies date-based filters, and uses lag functions to compare sequential SMS events per customer and phone number. The logic ensures only relevant SMS traffic is evaluated against opt-out rules, with results stored in reporting tables for analytics.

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
    PROC["sp_insert_RPT_SMS_Optout_Excpt_2"]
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
