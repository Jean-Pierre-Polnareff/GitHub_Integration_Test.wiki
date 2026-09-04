# sp_insert_fact_dial_excpt_call_attempts

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_call_attempts |

---

## Description

The stored procedure refreshes a fact table that tracks call attempts subject to various dialer‑exception rules. It begins by removing existing rows for the relevant time window and a set of exception identifiers, ensuring that only the most recent data is retained. Next, it builds a temporary collection of outbound customer calls from the core fact table, limiting the records to those falling within a 31‑day span anchored to the supplied date (or the current date when none is provided). These call records are then joined with a radius‑call log to enrich them with service‑ and client‑level details, while applying a series of filters that exclude SMS‑related traffic, specific service names, and certain client identifiers based on configuration tables.

From this enriched set, the procedure derives a series of flag columns that indicate the call’s geographic state, phone‑type classification, and whether it represents a contact. Using these flags, it aggregates the distinct call counts by key dimensions such as source system, call date, client parent, and service identifiers. The aggregated rows are then split into multiple subsets, each corresponding to a specific dialer‑exception rule (e.g., limits on call attempts for particular states, phone types, or time frames). Each subset is labeled with the appropriate exception identifier and combined via a union operation.

Finally, the unified exception rows are inserted into the target fact table, preserving the exception identifier, client and source‑system keys, the call date, the client parent, and the aggregated count of records. This process keeps the fact table current with the latest call‑attempt counts that are subject to the configured dialer‑exception policies.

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
    PROC["sp_insert_fact_dial_excpt_call_attempts"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.PhonePositions")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC10[("DW_RETENTION.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress")] --> PROC
    SRC11[("DW_RETENTION.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress")] --> PROC
    SRC12[("DW_RETENTION.dbo.Dial_Excpt_LiveVox_Rules")] --> PROC
    SRC13[("DW_RETENTION.dbo.Dial_Excpt_PhoneType")] --> PROC
    SRC14[("DW_RETENTION.dbo.Dial_Excpt_State_Rules")] --> PROC
    SRC15[("DW_RETENTION.dbo.zip_scf")] --> PROC
    SRC16[("DW_RETENTION.dbo.zipcodes")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.fact_dial_expt_call_attempts")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts")]
```

---

## Read Tables

| Table |
|-------|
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
| client_analytics.dbo.fact_dial_expt_call_attempts | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts | DELETE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
