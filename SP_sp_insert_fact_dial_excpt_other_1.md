# sp_insert_fact_dial_excpt_other_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_other_1 |

---

## Description

The stored procedure `[dbo].[sp_insert_fact_dial_excpt_other]` processes call data to identify and insert dialer exceptions for specific states (WA, NY, WV) into fact tables. It begins by setting the end date to yesterday's start time and clears existing exception count records for that date. It then prepares a list of relevant exception IDs (5-8) from a dimension table. Call data from the last 31 days is filtered for outbound calls meeting specific criteria (client, platform, result exclusions) and stored in a temporary table. Sequence numbers are generated for calls partitioned by customer and state flags to enable exception detection. Exceptions are identified by joining this sequenced data to find call patterns violating thresholds (e.g., 3 WA calls in 7 days, 2 NY calls in 7 days, 2 WV contacts/week, 10 WV attempts/week). Exception counts are aggregated by date and exception ID, combined with total call counts, and inserted into a summary table. Finally, detailed exception records are inserted into the fact table, ensuring no duplicates exist based on key fields. The procedure handles multiple state-specific rules through unified logic using temporary tables and set-based operations.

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
    PROC["sp_insert_fact_dial_excpt_other_1"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.zip_scf")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.zipcodes")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_other_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_other")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count |
| CLIENT_ANALYTICS.dbo.zip_scf |
| CLIENT_ANALYTICS.dbo.zipcodes |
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
