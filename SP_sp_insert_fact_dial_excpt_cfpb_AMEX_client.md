# sp_insert_fact_dial_excpt_cfpb_AMEX_client

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_AMEX_client |

---

## Description

This stored procedure identifies and records specific dialing exceptions for Amex‑related client data based on three compliance rules. It first removes any existing exception records for the target date (defaulting to yesterday if no end date is supplied) for the three exception types it manages. Next, it builds a temporary set that pairs each relevant exception identifier with the source system for the same date, ensuring a row exists even when no exceptions are found. The procedure then gathers outbound call data from the fact table for the preceding 31 days, joining it with radius call details to enrich each call with live‑vox results and client attributes. Using windowed lag functions, it determines whether a call represents the 21st attempt within seven days at the consumer level, whether a call follows a recent right‑party contact within seven days, or whether an account has exceeded seven attempts in a seven‑day window. Calls meeting any of these conditions are inserted into an exceptions table. The procedure aggregates the counts of these exceptions per date, source system, and exception type, inserts zero‑filled rows where appropriate, and finally loads the distinct exception records into the fact table, avoiding duplicates. Optionally, an email summary can be generated when exceptions are detected, though that portion is commented out in the current script. Overall, the routine automates the detection, counting, and storage of Amex‑specific dialing compliance violations for reporting and monitoring purposes.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @end | DATETIME |
| @cnt | INT |
| @body | VARCHAR |
| @subject | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_cfpb_AMEX_client"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC3[("DW_MSTR_DM.DBO.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable |
| DW_MSTR_DM.DBO.DimClient |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
