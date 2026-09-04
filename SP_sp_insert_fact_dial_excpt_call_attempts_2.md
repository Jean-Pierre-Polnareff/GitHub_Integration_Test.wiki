# sp_insert_fact_dial_excpt_call_attempts_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_call_attempts_2 |

---

## Description

The stored procedure refreshes a fact table that tracks dialer‑exception call‑attempt metrics. It begins by removing existing rows for the most recent thirty‑one‑day window to ensure the data set reflects only the latest activity. Next, it gathers outbound customer‑call records from the data warehouse, joining them with call‑detail information from the RadiusCall table and filtering out unwanted services, SMS traffic, and specific client exclusions. The call data is then enriched with dimensional attributes such as source system, date, client parent, and various state‑ and phone‑type flags derived from reference tables. Using these flags, the procedure creates separate subsets of calls that correspond to each defined exception rule (e.g., state‑specific limits on call attempts per time period, distinctions between home, POE, and other phone types, and special handling for certain clients or call centers). For each subset it calculates a distinct count of call attempts, preserving the exception identifier, client, source system, call date, and parent client. Finally, it inserts these aggregated counts into the target fact table, providing a ready‑to‑query summary of dialer‑exception call attempts for reporting and compliance purposes.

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
    PROC["sp_insert_fact_dial_excpt_call_attempts_2"]
    SRC1[("CLIENT_ANALYTICS.dbo.Dial_Excpt_1stParty_Services_Exclude_or_Suppress")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.Dial_Excpt_ClientID_Exclude_or_Suppress")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.Dial_Excpt_LiveVox_Rules")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.Dial_Excpt_PhoneType")] --> PROC
    SRC5[("CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules")] --> PROC
    SRC6[("CLIENT_ANALYTICS.dbo.zip_scf")] --> PROC
    SRC7[("CLIENT_ANALYTICS.dbo.zipcodes")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.PhonePositions")] --> PROC
    SRC15[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC16[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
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
| CLIENT_ANALYTICS.dbo.Dial_Excpt_PhoneType |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules |
| CLIENT_ANALYTICS.dbo.zip_scf |
| CLIENT_ANALYTICS.dbo.zipcodes |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.PhonePositions |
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
