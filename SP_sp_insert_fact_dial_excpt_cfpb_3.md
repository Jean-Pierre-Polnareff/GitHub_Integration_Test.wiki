# sp_insert_fact_dial_excpt_cfpb_3

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_3 |

---

## Description

The stored procedure sp_insert_fact_dial_excpt_cfpb identifies and inserts dialer exceptions for CFPB new rules into the fact_dial_excpt table. It begins by deleting existing records from fact_dial_excpt_CRM_level_count for a specific date (defaulting to yesterday) for exception IDs 9 and 10, excluding certain source systems. It then creates a temporary table #t containing a cartesian product of dates, source systems, and exception IDs for the target date. The procedure processes call data from FactCustomerCall and RadiusCall tables over the last 31 days, applying numerous filters to exclude specific call centers, service types, and invalid records. It enriches this data with customer, employee, and client details while calculating lagged values to detect calling patterns. Two exception types are identified: ID 9 flags when fewer than 7 days pass between the current call and the 7th previous call for the same customer, and ID 10 flags when a call occurs within 7 days after an RPC or specific livevox result for certain clients. Invalid Amex client IDs trigger an email alert. The procedure inserts exception counts into fact_dial_excpt_CRM_level_count (including zeros for non-occurring combinations) and finally inserts detailed exception records into fact_dial_excpt, avoiding duplicates. The overall purpose is to daily monitor and record CFPB compliance violations related to calling frequency and post-contact restrictions.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_3"]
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
