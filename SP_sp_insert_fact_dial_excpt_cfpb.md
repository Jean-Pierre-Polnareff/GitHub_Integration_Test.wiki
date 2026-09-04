# sp_insert_fact_dial_excpt_cfpb

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb |

---

## Description

This stored procedure is designed to enforce the Consumer Financial Protection Bureau’s dialing restrictions by detecting violations and recording them in a fact table. It first removes any existing exception records for the target date range, specifically for two exception types and a set of source systems. Then it builds a Cartesian product of those exception types and source systems to serve as a template for counting exceptions per day. The procedure gathers outbound customer call data from the last 31 days, applying numerous filters that exclude certain dispositions, service names, call center attributes, and specific client identifiers deemed exempt under business rules. Using window functions, it evaluates each call against two CFPB rules: whether a customer has been called seven or more times within a sliding seven‑day window, and whether a call follows a right‑party contact within seven days. Calls that meet either condition are flagged as exceptions. The procedure aggregates these flags to produce daily counts per source system and exception type, inserts zero‑filled rows where no calls occurred, and finally inserts the detailed exception rows into the fact table, avoiding duplicates. Throughout, it also sends an email alert when unexpected client identifiers appear in the data, ensuring data quality stakeholders are notified. The overall goal is to maintain compliance reporting for dialing activities.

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
    PROC["sp_insert_fact_dial_excpt_cfpb"]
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
