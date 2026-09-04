# sp_insert_fact_dial_excpt_compliance_check

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_compliance_check |

---

## Description

The stored procedure begins by removing any previously loaded summary rows for the prior day from a fact table that tracks exception counts by source system and exception type. It then builds a temporary cross‑join of all relevant exception categories and source systems for that day to serve as a scaffold for later aggregation.

Next, the procedure gathers a set of outbound customer calls from the fact call table, enriching them with customer, employee, source‑system, date, time‑zone, and service‑level details. It also computes a lagged call timestamp to detect multiple calls within the same day for the same customer.

Using this call set, the procedure populates two helper tables that capture the first occurrence of certain restricted call outcomes (e.g., attorney handling, bankruptcy, deceased, debtor dispute, DNC) for each customer and source system over a rolling window. These tables are then joined back to the call set to flag any subsequent calls that violate business rules: more than three attempts in a day, any call after a lifetime‑restricted event, and any call placed outside the permissible local‑time window (8 a.m.–9 p.m.). Each flagged call is inserted into an exceptions table, annotated with the specific rule identifier.

Finally, the procedure aggregates the exceptions by day, source system, and rule, left‑joining the counts to the scaffold table to ensure zero counts are recorded when appropriate, and inserts the resulting summary rows into the fact table. It also inserts any newly discovered exception details into a detailed fact table, avoiding duplicates. The overall effect is to refresh daily compliance‑exception metrics and supporting detail records for reporting and monitoring purposes.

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
    PROC["sp_insert_fact_dial_excpt_compliance_check"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.TimeZoneByState")] --> PROC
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
