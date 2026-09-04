# sp_insert_fact_dial_excpt_cfpb_other

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_other |

---

## Description

This stored procedure identifies and logs dialer exceptions related to CFPB (Consumer Financial Protection Bureau) rules for outbound calls made by a specific client (RGS-CCS) on the PROD platform. It processes call data from the last 31 days (or a specified start date) to detect two specific violation patterns:  
1. **Rule 9**: More than 7 call attempts within a rolling 7-day window for the same account.  
2. **Rule 10**: Any call attempt made within 7 days following a Right Party Contact (RPC) call.  

The procedure begins by cleaning up yesterday’s exception counts from a summary table. It then prepares a list of relevant exception types (IDs 9 and 10) and gathers qualifying call records, excluding invalid entries (e.g., 800-number tests, non-PROD accounts). Using window functions, it checks each call against historical call patterns for the same account to flag potential exceptions.  

Flagged exceptions are temporarily stored, deduplicated against existing records, and inserted into a detailed fact table. Simultaneously, it aggregates exception counts by date and exception type, combining them with total call volume for the day to update a summary table—ensuring only days with actual call activity are recorded. This automation supports compliance monitoring by systematically tracking rule violations for reporting and audit purposes.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_other"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_other_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_other")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_other_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_other | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
