# sp_insert_fact_dial_excpt_cfpb_call_attempts

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_call_attempts |

---

## Description

This stored procedure processes call attempt data to identify and insert records for CFPB (Consumer Financial Protection Bureau) dialer exceptions into a fact table. It begins by removing existing records for the last 31 days related to specific exception IDs (9 and 10) from the target fact table, excluding certain source systems. It then creates temporary tables to hold filtered call data: one from the FactCustomerCall table for outbound calls within the date range, excluding specific call centers, and another from the RadiusCall table joined with exception rule tables to apply CFPB-specific filters (like excluding certain services, call centers, and results). These temporary tables are joined to form a combined call dataset, which is further enriched with dimension data (source system, customer, date, employee, client, product) and filtered using client-based exclusion rules. Invalid client IDs are removed. The procedure then aggregates call counts by client, source system, date, client parent, RPC status, and call result identifiers. Finally, it inserts two sets of exception records into the fact table: one for exception ID 9 (representing a 7-attempts-per-7-day sliding window rule) and another for exception ID 10 (representing a post-RPC zero-attempts-for-7-days rule), derived from the aggregated call data. The overall purpose is to populate the fact table with summarized call attempt counts that violate CFPB dialer rules for downstream reporting and compliance monitoring.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_call_attempts"]
    SRC1[("CLIENT_ANALYTICS.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.Dial_Excpt_LiveVox_Rules")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimCustomerProduct")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.fact_dial_expt_call_attempts")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_LiveVox_Rules |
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
| client_analytics.dbo.fact_dial_expt_call_attempts | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts | DELETE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
