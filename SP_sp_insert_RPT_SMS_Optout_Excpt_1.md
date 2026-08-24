# sp_insert_RPT_SMS_Optout_Excpt_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_SMS_Optout_Excpt_1 |

---

## Description

The stored procedure processes SMS opt-out exceptions by analyzing call data to identify specific scenarios where SMS messages were sent in violation of opt-out requests or messaging frequency policies. It begins by refreshing a lookup table for Amex client codes with segment classifications from a remote server. The procedure then cleans up prior day's exception counts in the CRM-level reporting table.

Using temporary tables, it isolates SMS-related call records from the last 31 days, joining customer, call, and phone details while filtering for relevant message types. It calculates sequential event patterns using window functions to determine if previous calls were stops, deliveries, or inbound messages.

The core logic identifies three exception types: 
1) Messages sent after a stop request with specific timing and delivery conditions
2) Messages sent within 1-2 days of a prior successful delivery (with service-specific exclusions and date boundaries)
3) Messages sent within dynamically determined thresholds (4-7 days) based on client segments, services, and date ranges

Exception records are aggregated to count daily occurrences per source system and exception type for CRM-level reporting, while detailed exception records are inserted into customer-level reporting after deduplication. Finally, the procedure triggers a secondary process to handle detailed SMS opt-out logging for the same timeframe. The entire workflow ensures compliant SMS messaging by flagging violations of stop requests and frequency limits across various client segments and services.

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
    PROC["sp_insert_RPT_SMS_Optout_Excpt_1"]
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
