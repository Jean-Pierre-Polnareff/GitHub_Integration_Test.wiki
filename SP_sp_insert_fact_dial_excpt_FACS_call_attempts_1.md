# sp_insert_fact_dial_excpt_FACS_call_attempts_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_FACS_call_attempts_1 |

---

## Description

This stored procedure processes call‑detail records from a source system to identify and aggregate call attempts that fall under specific dialer exception rules, then inserts the results into a fact table used for reporting. It begins by removing any existing rows in the target fact table for the preceding 31‑day window that match a set of exception identifiers and a designated source system, ensuring a clean slate for the refresh. Next, it builds a temporary set of call records for the same period, enriching each call with flags that indicate the customer’s state, the type of phone number used, and whether the call resulted in a right‑party contact. These flags are derived by joining the call history with customer, area‑code, ZIP‑code, and configuration tables that define which states and phone types are relevant to the exception logic. After the enriched call set is assembled, the procedure creates another temporary table that lists each call as a potential match for every applicable exception rule, assigning the appropriate exception identifier and preserving the aggregated count of records per day, client, and parent entity. Finally, the procedure inserts the exception‑tagged, aggregated rows into the target fact table, making the data available for downstream analysis and reporting on dialer compliance. The overall purpose is to maintain a daily summary of call attempts that trigger specific state‑based dialing restrictions, facilitating monitoring and adherence to regulatory limits.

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
    PROC["sp_insert_fact_dial_excpt_FACS_call_attempts_1"]
    SRC1[("--CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.AreaCodes")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.Dial_Excpt_PhoneType")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules")] --> PROC
    SRC5[("CLIENT_ANALYTICS.dbo.zip_scf")] --> PROC
    SRC6[("CLIENT_ANALYTICS.dbo.zipcodes")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.fact_dial_expt_call_attempts")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts")]
```

---

## Read Tables

| Table |
|-------|
| --CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules |
| CLIENT_ANALYTICS.dbo.AreaCodes |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_PhoneType |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules |
| CLIENT_ANALYTICS.dbo.zip_scf |
| CLIENT_ANALYTICS.dbo.zipcodes |
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.TblClientStreams |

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
