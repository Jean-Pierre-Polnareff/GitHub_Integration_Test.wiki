# sp_insert_fact_dial_excpt_FACS_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_FACS_1 |

---

## Description

This stored procedure processes dialer exception records for the FACS source system. It begins by setting the end date to yesterday at midnight. It then clears existing exception count records for yesterday from a summary table. Next, it creates a temporary table containing all valid exception types and source system combinations for yesterday. 

The procedure gathers call history data from the last 31 days, enriching it with customer state information, area code details, and phone type classifications using reference tables. It sequences these calls per customer and phone number to identify patterns. Using these sequences, it detects specific exception conditions: excessive calling attempts in Massachusetts (general, home, and non-home/non-POE phones), Washington, New York, West Virginia (contact and attempt limits per week), and District of Columbia. 

Exceptions are identified by comparing current calls with historical calls within defined time windows (7 or 30 days) using sequence numbers. The procedure then populates a summary table with exception counts per day, ensuring zero counts are recorded for days with calls but no exceptions. Finally, it inserts new exception records into the main fact table, avoiding duplicates by checking for existing entries. The logic implements business rules governing call frequency limits per state and phone type to flag potential dialer violations.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @end | DATETIME |
| @model_id | INT |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_FACS_1"]
    SRC1[("--CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.AreaCodes")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.Dial_Excpt_PhoneType")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules")] --> PROC
    SRC5[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC6[("CLIENT_ANALYTICS.dbo.zip_scf")] --> PROC
    SRC7[("CLIENT_ANALYTICS.dbo.zipcodes")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| --CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules |
| CLIENT_ANALYTICS.dbo.AreaCodes |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_PhoneType |
| CLIENT_ANALYTICS.dbo.Dial_Excpt_State_Rules |
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.zip_scf |
| CLIENT_ANALYTICS.dbo.zipcodes |
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
