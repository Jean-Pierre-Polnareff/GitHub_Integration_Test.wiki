# sp_insert_fact_dial_excpt_cfpb_4

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_4 |

---

## Description

This stored procedure processes recent outbound call data to identify dial‑exceptions that correspond to new CFPB regulations. It first removes any previously stored exception counts for the target date, then builds a temporary set of call records from the fact table that meet specific business filters (outbound calls, excluded call centers, date window, and various validation checks). From this filtered set it derives two exception categories: calls that represent a seventh attempt within a sliding seven‑day window, and calls that occur after a right‑party contact (or certain LiveVox results) where no further attempts are allowed for seven days. The procedure also validates client identifiers for a particular source system, logs any invalid identifiers, and sends a notification email when such issues are found. Finally, it aggregates the exception counts by date, source system, and exception type, inserts zero‑filled rows where no exceptions occurred, and inserts the detailed exception records into the fact table, ensuring no duplicates are added. The overall purpose is to maintain an up‑to‑date record of dial‑rule violations for reporting and compliance monitoring.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_4"]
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
    SRC14[("dw_staging.dbo.TMP_axp_unlist_clientid")] --> PROC
    SRC15[("dw_staging.dbo.TMP_axp_unlist_clientid'")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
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
