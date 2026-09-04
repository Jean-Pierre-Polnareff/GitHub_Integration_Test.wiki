# sp_insert_fact_dial_excpt_cfpb_call_attempts_client

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_call_attempts_client |

---

## Description

The stored procedure `sp_insert_fact_dial_excpt_cfpb_call_attempts_client` manages the insertion of call attempt records related to CFPB compliance exceptions into a fact table. It begins by removing existing records for the last 31 days from `fact_dial_expt_call_attempts` for specific exception IDs (33 and 34) and source systems (2 and 10) to ensure fresh data processing. 

The procedure then gathers relevant call data from two source systems. First, it collects outbound call details from `FactCustomerCall` within a 31-day window, excluding certain call centers. Second, it retrieves call outcomes from `RadiusCall`, applying filters to exclude SMS/text-related results, specific service names, and call centers, while incorporating CFPB-specific rules from `Dial_Excpt_LiveVox_Rules` and suppression lists from `Dial_Excpt_1stParty_Services_Exclude_or_Suppress`. 

These datasets are joined on session identifiers and further enriched with dimensional data from `DimSourceSystem`, `DimCustomer`, `DimDate`, `DimEmployee`, and `DimClient`. Additional filters exclude specific product types, toll-free numbers with unknown customers, and clients marked for exclusion in `Dial_Excpt_ClientID_Exclude_or_Suppress`. The data is aggregated by customer, source system, call date, client parent, RPC status, and livevox attributes to compute daily call attempt counts. 

Finally, the procedure inserts two exception types into the fact table: 
- Exception ID 33 represents all aggregated call attempts (CFPB 7-attempts-in-7-days rule). 
- Exception ID 34 represents attempts following an RPC or specific livevox results (CFPB post-RPC zero-attempts rule), derived from the same aggregated data but filtered for RPC-positive outcomes. This supports CFPB rule monitoring for designated clients like Sallie Mae, Navient, and Southwood.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_call_attempts_client"]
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
