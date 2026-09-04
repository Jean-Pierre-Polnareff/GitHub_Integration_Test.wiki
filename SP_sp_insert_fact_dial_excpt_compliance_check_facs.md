# sp_insert_fact_dial_excpt_compliance_check_facs

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_compliance_check_facs |

---

## Description

The stored procedure processes call data to identify and record compliance exceptions for outbound calls in the FACS system. It begins by deleting existing exception counts for yesterday from a summary table. It then creates a temporary table containing all combinations of exception types (IDs 14-21) and the FACS source system for yesterday's date. 

Next, it builds a temporary call dataset from FACS outbound calls, enriching it with derived fields like localized time, phone type flags, and lagged call times for attempt counting. The procedure then identifies first-ever restricted calls (for specific contact codes like RAT, WPC, RDA, DNC) and stores them in dedicated tracking tables. 

Using this call data, it generates exception records by applying multiple compliance rules: excessive daily attempts (more than 3 calls per day), post-restriction calls (after DNC, attorney representation, bankruptcy, deceased status, or debtor disputes), and time-of-day violations (calls outside 8 AM-9 PM local time). Each exception type is assigned a specific ID. 

The procedure ensures zero counts are recorded for exception types with no violations but valid call volume yesterday. Finally, it inserts new exception details into a fact table, avoiding duplicates by only adding records not already present based on call history fact ID. The overall purpose is to maintain daily compliance monitoring records for FACS outbound calling activities.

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
    PROC["sp_insert_fact_dial_excpt_compliance_check_facs"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.TimeZoneByState")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.vwca_CALL_HISTORY_FACT")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.build_first_ever_restricted_Calls")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.build_first_ever_restricted_DNC_Calls")]
    PROC --> TGT3[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT4[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.TimeZoneByState |
| DW_MSTR_DM.dbo.vwca_CALL_HISTORY_FACT |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.build_first_ever_restricted_Calls | INSERT |
| CLIENT_ANALYTICS.dbo.build_first_ever_restricted_DNC_Calls | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
