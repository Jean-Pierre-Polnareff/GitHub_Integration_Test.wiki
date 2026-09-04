# sp_insert_fact_dial_excpt_cfpb_facs_call_Attempts

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_facs_call_Attempts |

---

## Description

This stored procedure processes call attempt data from the FACS system to populate a fact table for dialer exception tracking under CFPB regulations. It begins by clearing existing records for the last 31 days from the target fact table for specific exception types (IDs 9 and 10) related to the FACS source system. 

The procedure then aggregates outbound call data from the CALL_HISTORY_FACT table, joining with customer and client stream details. It filters for valid calls within the specified date range, excludes internal calls and certain termination codes, and ignores placeholder customer IDs. The aggregation groups calls by client, call date, client parent stream, adjusted right-party contact flag, and contact code, counting occurrences per group.

Subsequently, it creates two exception datasets: one assigning all aggregated records to exception ID 9 (representing CFPB's 7-attempts-per-7-day rule), and another filtering for right-party contacts (excluding specific contact codes) assigned to exception ID 10 (representing CFPB's post-RPC contact restriction). 

Finally, it inserts these exception records into the target fact table, preserving the client identifier, source system constants, call date, client parent hierarchy, and call count. This prepares daily summary counts per client for downstream CFPB compliance monitoring, enabling rule evaluation against the defined exception criteria without altering the raw call data. The procedure ensures only relevant FACS-sourced outbound call attempts are considered for these specific regulatory exceptions.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_facs_call_Attempts"]
    SRC1[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.fact_dial_expt_call_attempts")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.fact_dial_expt_call_attempts | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts | DELETE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
