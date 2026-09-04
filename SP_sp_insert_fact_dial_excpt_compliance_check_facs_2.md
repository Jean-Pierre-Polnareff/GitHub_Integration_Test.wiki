# sp_insert_fact_dial_excpt_compliance_check_facs_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_compliance_check_facs_2 |

---

## Description

The stored procedure processes outbound call records for a specified system (FACS) to identify compliance‑related exceptions and aggregates them for reporting. It begins by removing any existing exception counts for the previous day from a fact table, ensuring a clean slate for the new load. A temporary set of all possible combinations of exception types and the source system is built for the target date, which later serves as a scaffold for zero‑filled results.

Next, the procedure extracts recent outbound calls from the call‑history fact table, enriching each record with customer, client, and time‑zone details, and calculates a lagged call timestamp to detect multiple attempts within a day. Using this enriched call set, it populates two helper tables that capture the first occurrence of specific restricted contact outcomes (such as attorney handling, bankruptcy, deceased, dispute, and DNC flags) for each customer and phone number.

With the base call data and the restriction tables ready, the procedure defines individual exception rules: more than three call attempts in a day, calls after a DNC, attorney, bankruptcy, deceased, or dispute flag, and calls placed outside the permitted local‑time window (8 am–9 pm). Each rule flags qualifying call rows and inserts them into an exceptions temporary table.

Finally, the procedure aggregates the exception counts per day, exception type, and source system, left‑joins this to the scaffold of all possible combinations to ensure zero counts where appropriate, and inserts the results into a fact table for downstream reporting. It also inserts the detailed exception rows into a separate fact table, avoiding duplicates by checking against existing entries. The overall effect is a daily refresh of compliance exception metrics for the FACS source system.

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
    PROC["sp_insert_fact_dial_excpt_compliance_check_facs_2"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.TimeZoneByState")] --> PROC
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
