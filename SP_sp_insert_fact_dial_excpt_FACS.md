# sp_insert_fact_dial_excpt_FACS

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_FACS |

---

## Description

The procedure begins by accepting an optional start date; if none is supplied it defaults to the current date. It then determines a reference date representing yesterday. Using this reference, it removes any existing rows from a summary table that pertain to yesterday for a specific set of exception types and a particular source system.  

Next, the procedure builds a temporary collection of call records from the call history fact table, enriching them with geographic and phone‑type flags derived from lookup tables and limiting the data to the last month, excluding inbound calls and certain test accounts.  

From this call set it generates sequence numbers for each customer based on combinations of state, phone type, and contact outcome, which are then used to detect patterns that violate predefined dialing rules (such as too many calls within a sliding window or too many contacts in a week). Each detected violation is captured as an exception record with its associated metadata.  

The procedure then aggregates the exceptions by date, source system, and exception type, left‑joins this aggregation with a cartesian product of all possible exception types and the source system for yesterday, and inserts the resulting counts—substituting zero where no exceptions occurred—into a count‑level fact table.  

Finally, it inserts the individual exception rows into a detailed fact table, ensuring that only those exceptions not already present are added. Throughout, the process uses temporary tables and set‑based operations to efficiently handle large volumes of call data while maintaining referential integrity.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @end | DATETIME |
| @model_id | INT |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_FACS"]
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
