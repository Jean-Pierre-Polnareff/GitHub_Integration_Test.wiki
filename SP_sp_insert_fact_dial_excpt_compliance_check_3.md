# sp_insert_fact_dial_excpt_compliance_check_3

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_compliance_check_3 |

---

## Description

The stored procedure begins by removing any existing rows from a target fact table that correspond to the previous day’s data, ensuring a clean slate for the refresh. It then builds a temporary cross‑join of all relevant dial‑exception types and source systems for that same day. Next, it extracts outbound customer call records from the fact table, limiting them to a one‑month window anchored by the supplied start date, and enriches them with call‑detail information from a radius call table after applying several service‑name and result‑based filters.  

Using this enriched call set, the procedure populates two lookup tables that capture the first occurrence of specific restricted outcomes (such as attorney handling, bankruptcy, deceased, debtor dispute, and DNC) per customer and source system over the past week.  

With the lookup tables in place, it derives a set of exception records by applying a series of compliance rules: limiting daily call attempts, prohibiting calls after a DNC or other restricted event, enforcing time‑of‑day restrictions based on the customer’s local time zone, and flagging calls made after a customer’s cancellation date. Each rule produces rows tagged with the appropriate exception identifier.  

Finally, the procedure aggregates the exception counts by date, source system, and exception type, inserting zero‑filled rows where no calls occurred, and then inserts the detailed exception rows into the fact table, avoiding duplicates by checking against existing entries. This results in a refreshed, rule‑based compliance‑exception dataset ready for reporting.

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
    PROC["sp_insert_fact_dial_excpt_compliance_check_3"]
    SRC1[("CLIENT_ANALYTICS.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.TimeZoneByState")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.build_first_ever_restricted_Calls")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.build_first_ever_restricted_DNC_Calls")]
    PROC --> TGT3[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT4[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress |
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |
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
