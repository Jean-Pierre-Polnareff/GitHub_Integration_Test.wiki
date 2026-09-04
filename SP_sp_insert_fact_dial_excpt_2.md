# sp_insert_fact_dial_excpt_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_2 |

---

## Description

The stored procedure processes outbound customer call data to detect and record dialer exceptions according to state‑specific calling limits and suppression rules. It begins by removing any existing exception‑count records for the target date from a summary table, then creates a Cartesian product of exception types and source systems to ensure a row exists for each combination. Next, it gathers call details for a 31‑day window, enriching them with customer, employee, client, date, and geographic attributes while applying filters that exclude deactivated customers, certain client IDs, SMS‑related services, and records flagged for suppression via configuration tables. Using window functions, the procedure assigns sequential ranks to calls partitioned by customer and various phone‑type/state flags, enabling calculation of intervals between calls. It then evaluates those sequences against defined thresholds (e.g., maximum attempts within sliding or weekly periods) for each state rule, generating a set of exception rows that also respect additional exclusion lists for specific services, client IDs, and call‑center IDs. Finally, the procedure inserts distinct exception records into the fact table, avoiding duplicates, and populates a daily count table with the number of exceptions per exception type and source system, zero‑filling missing combinations where call volume exists. The overall purpose is to identify and store dialing compliance violations for reporting and monitoring.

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
    PROC["sp_insert_fact_dial_excpt_2"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.PhonePositions")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC11[("DW_RETENTION.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress")] --> PROC
    SRC12[("DW_RETENTION.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress")] --> PROC
    SRC13[("DW_RETENTION.dbo.Dial_Excpt_LiveVox_Rules")] --> PROC
    SRC14[("DW_RETENTION.dbo.Dial_Excpt_PhoneType")] --> PROC
    SRC15[("DW_RETENTION.dbo.Dial_Excpt_State_Rules")] --> PROC
    SRC16[("DW_RETENTION.dbo.zip_scf")] --> PROC
    SRC17[("DW_RETENTION.dbo.zipcodes")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.PhonePositions |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |
| DW_RETENTION.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress |
| DW_RETENTION.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress |
| DW_RETENTION.dbo.Dial_Excpt_LiveVox_Rules |
| DW_RETENTION.dbo.Dial_Excpt_PhoneType |
| DW_RETENTION.dbo.Dial_Excpt_State_Rules |
| DW_RETENTION.dbo.zip_scf |
| DW_RETENTION.dbo.zipcodes |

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
