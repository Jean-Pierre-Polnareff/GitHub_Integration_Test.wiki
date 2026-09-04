# sp_insert_fact_dial_excpt_cfpb_facs_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_facs_1 |

---

## Description

The stored procedure identifies and inserts dialer exceptions for CFPB new rules into the fact_dial_excpt table. It begins by setting a variable for yesterday's date at midnight. It then deletes existing records from a summary table for yesterday related to specific exception IDs and source system. Next, it creates a temporary table containing a Cartesian product of source systems and exception IDs for yesterday. Another temporary table is populated with call history data from the last 31 days, filtering for outbound calls with specific data sources and termination codes, and including calculated fields like call start time, week ID, and flags for right party contact. A third temporary table identifies two types of exceptions: one for seven or more calls within a sliding seven-day window, and another for calls made within seven days after a right-party contact (excluding certain contact codes). The procedure then updates the summary table with exception counts for yesterday, joining the exception data with call counts to ensure only days with calls are recorded. Finally, it inserts new exception records into the detailed fact table, avoiding duplicates by checking for missing keys in the target table. The process focuses on enforcing CFPB rules regarding call frequency and post-contact restrictions.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_facs_1"]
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
