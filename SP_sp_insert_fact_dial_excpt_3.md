# sp_insert_fact_dial_excpt_3

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_3 |

---

## Description

This stored procedure populates dial‑exception fact tables by evaluating outbound customer calls against a set of regulatory and business rules that vary by state, phone type, and call characteristics. It begins by clearing prior exception counts for the target date from a summary table, then builds a Cartesian product of exception identifiers and source systems to ensure a row exists for each combination even when no exceptions occur. The procedure gathers call data from the fact customer call table, enriches it with radius call details, customer and employee dimensions, and applies a series of filters to exclude deactivated customers, certain client IDs, SMS‑related services, and livevox‑based exclusions. Using window functions, it assigns sequential ranks to calls partitioned by customer, state, and phone type, enabling the detection of patterns such as excessive call frequency within sliding time windows or weekly limits. Each detected pattern maps to a specific exception identifier, and the procedure inserts those records into a detailed exception fact table while avoiding duplicates. Finally, it aggregates the exceptions by date, source system, and exception type, inserting the counts into a summary table for reporting purposes, ensuring that days with zero calls are still represented with a count of zero. The overall flow automates the identification and storage of dialer compliance violations for downstream analysis and monitoring.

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
    PROC["sp_insert_fact_dial_excpt_3"]
    SRC1[("CLIENT_ANALYTICS.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.Dial_Excpt_LiveVox_Rules")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.Dial_Excpt_PhoneType")] --> PROC
    SRC5[("CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules")] --> PROC
    SRC6[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC7[("CLIENT_ANALYTICS.dbo.zip_scf")] --> PROC
    SRC8[("CLIENT_ANALYTICS.dbo.zipcodes")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC15[("DW_MSTR_DM.dbo.PhonePositions")] --> PROC
    SRC16[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC17[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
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
| CLIENT_ANALYTICS.dbo.Dial_Excpt_PhoneType |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules |
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.zip_scf |
| CLIENT_ANALYTICS.dbo.zipcodes |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.PhonePositions |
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
