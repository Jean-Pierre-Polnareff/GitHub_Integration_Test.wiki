# sp_ins_client_Citi_callsbystate

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_client_Citi_callsbystate |

---

## Description

The stored procedure first removes existing records from the target analytics table for the most recent fifteen‑day window, ensuring that any stale or duplicate data for that period is cleared. It then repopulates the table by gathering call activity from the source call‑history fact table, filtering to the same fifteen‑day span and to a specific client identifier. During this aggregation, the procedure joins several reference dimensions—customer, date, timezone, client stream, and employee—to enrich each call record with contextual attributes such as the customer’s state, the calendar month of the call, and related organizational details. For each unique combination of customer, call date, month, and state, it calculates the number of inbound and outbound calls, the total call volume, and the sum of a flag indicating adjusted RPCs. The resulting summarized rows are inserted into the analytics table, providing a refreshed snapshot of recent call performance broken down by geography and time. Finally, a series of grant statements assign view definition, execute, and alter permissions on the procedure to several security principals, allowing them to inspect, run, and modify the object as needed.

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
    PROC["sp_ins_client_Citi_callsbystate"]
    SRC1[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.LU_EMPLOYEE")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.TimeZoneByState")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.client_Citi_callsbystate")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.LU_EMPLOYEE |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.TimeZoneByState |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.client_Citi_callsbystate | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
