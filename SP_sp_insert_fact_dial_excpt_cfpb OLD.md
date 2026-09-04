# sp_insert_fact_dial_excpt_cfpb OLD

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb OLD |

---

## Description

The stored procedure processes call center data to identify and record regulatory exceptions related to CFPB calling rules. It begins by clearing previous exception counts for a specific date (defaulting to yesterday) for two exception types (7-call limit and post-RPC restrictions) across three source systems. It then builds a temporary dataset of calls from the last 31 days, applying extensive filters to exclude certain call types, dispositions, clients, and services based on business rules. Within this dataset, it calculates lagged values to detect calling patterns: calls where a customer received 7+ calls within 7 days, and calls occurring within 7 days after a previous right-party contact. 

The procedure includes data validation steps: it identifies and logs calls for a specific client ('veldos') with unauthorized customer IDs, triggers an email alert if such calls exist, and removes them from further processing. It then aggregates the identified exceptions by date, source system, and exception type to populate a summary table, ensuring only days with actual call activity are updated. Finally, it inserts detailed exception records into a fact table, avoiding duplicates by checking against existing entries. The overall purpose is to automate daily monitoring and reporting of potential CFPB compliance violations in outbound calling campaigns.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @end | DATETIME |
| @body1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_cfpb OLD"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimCustomerProduct")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC11[("dw_staging.dbo.TMP_axp_unlist_clientid")] --> PROC
    SRC12[("dw_staging.dbo.TMP_axp_unlist_clientid'")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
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
| dw_staging.dbo.TMP_axp_unlist_clientid |
| dw_staging.dbo.TMP_axp_unlist_clientid' |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
