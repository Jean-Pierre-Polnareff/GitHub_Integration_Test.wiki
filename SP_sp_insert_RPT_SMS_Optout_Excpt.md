# sp_insert_RPT_SMS_Optout_Excpt

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_SMS_Optout_Excpt |

---

## Description

The procedure begins by refreshing a lookup table that maps client codes to segmentation flags, pulling data from a remote source and enriching it with group information. It then removes any previously stored exception counts for the prior day to ensure a clean slate. A temporary Cartesian set of source systems and exception types is built to drive later aggregations.  

Next, the procedure extracts recent SMS‑related call records, joining call facts with call details and date dimensions, and applies a windowed lag analysis to identify sequences of messages per customer and phone number. Using these lagged values, it flags three distinct exception patterns: messages sent after a stop request with a sufficient gap, messages sent within a short window after a prior successful delivery, and messages sent within a weekly window for specific service groups, applying various business‑rule exclusions along the way.  

The flagged exceptions are then aggregated by exception type, date, and source system to produce counts, while also retrieving the total number of SMS sent for the same period. These counts are inserted into a CRM‑level reporting table, but only when there was at least one SMS sent. Finally, the detailed exception rows are inserted into a customer‑level reporting table, ensuring that each session is recorded only once. The overall effect is to populate daily exception summaries and detailed logs for downstream SMS opt‑out analysis.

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
    PROC["sp_insert_RPT_SMS_Optout_Excpt"]
    SRC1[("Amex.dbo.Amex_ClientCodes_LookupTable")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.Amex_Segment_Group")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_Excpt_Customer_level")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.dim_digital_sms_excpt")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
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
