# sp_insert_fact_dial_excpt_other_cfpb

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_other_cfpb |

---

## Description

This stored procedure populates fact tables that track dialer exceptions related to the CFPB’s new calling rules for non‑data‑warehouse CRM systems. It begins by removing any existing exception‑level count records for the previous day for the two exception identifiers it handles. Next, it builds a temporary list of the relevant exception IDs that are active across all clients. The procedure then gathers outbound call records from a source call table for a rolling 31‑day window (or from a supplied start date), filtering out test or invalid entries and adding several lagged values to enable sliding‑window calculations. Using these lagged columns, it identifies two types of exceptions: calls that represent a seventh attempt within a seven‑day sliding window, and calls that occur within seven days after a previous right‑party contact where no further contact is allowed. The identified exceptions are stored in another temporary table. The procedure then aggregates the exception counts by date and exception ID, left‑joins this aggregation to the list of active exception IDs, and inserts rows—including zero counts when no exceptions occurred—into a summary table that tracks daily exception totals per CRM system. Finally, it inserts the detailed exception rows into the main fact table, ensuring that duplicate entries for the same call and exception type are not added. The overall effect is to refresh daily exception statistics and detailed records for the specified CFPB rules.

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
    PROC["sp_insert_fact_dial_excpt_other_cfpb"]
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
