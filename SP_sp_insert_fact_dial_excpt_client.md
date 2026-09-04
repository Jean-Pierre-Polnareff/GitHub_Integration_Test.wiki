# sp_insert_fact_dial_excpt_client

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_client |

---

## Description

The stored procedure processes call center data to identify and record dialing exceptions for American Express (Amex) accounts under specific regulatory rules. It begins by clearing previous day's exception counts from a summary table. It then prepares a set of date-source system-exception type combinations for reporting. The core logic analyzes outbound calls from the last 31 days (or a specified period) for the Veldos client, filtering out certain services and first-party accounts. 

Call data is enhanced with geographical context using area code and ZIP code mappings to identify calls to specific states (Nevada, Connecticut, District of Columbia). Lagged call timing analysis detects patterns like immediate follow-ups after specific call outcomes (right party contact, left messages, wrong numbers) and excessive calling frequency per phone number or account within a day.

The procedure identifies first-time wrong party calls to establish lifetime calling restrictions. It then evaluates nine distinct exception rules including: calls immediately following an RPC or left message on the same day, calls after a wrong party call (lifetime ban), calls to restricted state areas/ZIP codes, exceeding 4 calls/day per number or 9 calls/day per account, and combined DC-specific rules involving weekly RPC limits and call frequency.

Exceptions are aggregated into a daily count per exception type and source system (only when calls occurred that day) for trend monitoring. Detailed exception records are inserted into a fact table, ensuring no duplicates by checking existing entries. This automation supports compliance monitoring by flagging potential regulatory violations in real-time calling campaigns.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @end | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_client"]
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
    SRC11[("dw_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Build_Amex_3P_First_Ever_WPC_Calls")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT3[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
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
| dw_MSTR_DM.dbo.RadiusPhone |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Build_Amex_3P_First_Ever_WPC_Calls | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
