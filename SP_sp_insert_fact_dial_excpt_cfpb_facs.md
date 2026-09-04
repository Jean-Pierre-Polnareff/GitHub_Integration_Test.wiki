# sp_insert_fact_dial_excpt_cfpb_facs

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_facs |

---

## Description

The stored procedure `sp_insert_fact_dial_excpt_cfpb_facs` identifies and inserts dialer exceptions related to CFPB rules into the fact table `fact_dial_excpt`. It begins by setting the end date to yesterday's date at midnight. It then deletes existing records for yesterday from the aggregate table `fact_dial_excpt_CRM_level_count` for specific exception IDs (9 and 10) and source system 4. A temporary table `#t` is created to hold a cartesian product of yesterday's date, source system 4, and the exception IDs 9 and 10 from the dimension table where `all_client_flag` is set. Another temporary table `#calls` is populated with call data from the last 31 days, filtering out invalid records and computing derived fields such as call start time, week ID, phone type flags, contact indicators, and lagged values for previous call times and RPC status. Exceptions are identified in two sets: exception ID 9 flags calls where the time since the seventh previous call is less than seven days, and exception ID 10 flags calls following an RPC (without a follow-up indicator) within seven days. These exceptions are stored in `#exceptions`. The procedure then ensures zero counts for yesterday in the aggregate table by left joining `#t` with aggregated exception counts and daily call counts, inserting rows only if calls occurred yesterday. Finally, it inserts new exception records from `#exceptions` into `fact_dial_excpt`, avoiding duplicates by checking for missing existing keys. The process ensures daily exception tracking and count maintenance for CFPB rule compliance.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_facs"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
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
