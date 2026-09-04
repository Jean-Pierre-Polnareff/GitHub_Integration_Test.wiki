# sp_insert_fact_dial_excpt_cfpb_client

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_client |

---

## Description

The procedure begins by accepting optional date parameters that default to the previous business day if not supplied. It first removes any existing exception records for the target date and specific exception types from a summary table. A temporary Cartesian product is then built to guarantee a row for each combination of source system and exception identifier for the date in question.  

Next, the procedure gathers outbound customer call records from the fact table for a 31‑day window, joining them with radius call details and applying a series of filters that exclude certain call centers, services, and live‑vox results while retaining only the relevant source systems. From this filtered set, it calculates the time of the seventh prior call for each consumer to detect when a consumer has been called more than seven times within a sliding seven‑day period. It also identifies calls that occur after a right‑party contact (or a specific live‑vox result) within the same window, flagging a second rule violation.  

These two sets of violations are combined into an exceptions table, which is then aggregated to produce a count of exceptions per date, source system, and exception identifier. The procedure inserts these counts into a summary table, ensuring zero counts are recorded for any date‑source‑system‑exception combination that had call activity but no violations. Finally, it inserts the detailed exception rows into the fact table, avoiding duplicates by checking against existing records. The overall effect is to refresh daily exception data for the designated clients and rules.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_client"]
    SRC1[("CLIENT_ANALYTICS.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.Dial_Excpt_LiveVox_Rules")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimCustomerProduct")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_LiveVox_Rules |
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerProduct |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |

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
