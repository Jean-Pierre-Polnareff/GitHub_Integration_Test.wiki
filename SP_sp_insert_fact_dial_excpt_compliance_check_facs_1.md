# sp_insert_fact_dial_excpt_compliance_check_facs_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_compliance_check_facs_1 |

---

## Description

The procedure begins by removing any existing exception‑count rows for the prior day from a fact table, ensuring a clean slate for the new calculations. It then builds a temporary cross‑join of all relevant exception types and the single source system to serve as a scaffold for counting. Next, it extracts a detailed set of outbound FACS calls, enriching each record with timestamps, timezone‑adjusted local times, and flags that identify the phone‑type and whether a live‑voice contact occurred. Using this call set, the procedure identifies the first occurrence of several restricted‑contact scenarios—such as Do‑Not‑Call, attorney representation, bankruptcy, deceased, and disputer flags—and stores them in helper tables for lifetime‑look‑back checks.  

With the call data and the first‑ever restriction tables, the procedure evaluates a series of business rules: limiting daily call attempts, enforcing lifetime bans after specific events, and prohibiting calls outside permissible local hours. Each rule violation is captured as an exception record in a temporary table.  

Finally, the procedure aggregates exception counts by date, source system, and exception type, inserting zero‑filled rows where no calls occurred, and inserts the detailed exception rows into the fact table that tracks compliance violations. The overall effect is to refresh daily compliance metrics for the FACS channel based on the supplied date window.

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
    PROC["sp_insert_fact_dial_excpt_compliance_check_facs_1"]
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
