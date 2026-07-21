# usp_RPT_TCPA_30_Day_Excpt_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_TCPA_30_Day_Excpt_1 |

---

## Description

The procedure begins by disabling row‑count messages and then builds a temporary collection of outbound call records from the fact table that fall within the last two months, belong to specific service types or call‑center names, and exclude certain result types such as SMS, text, or “No Answer”. It enriches this set by joining to dimension tables that provide details about the customer, client, source system, transaction type, and live‑vox call outcomes.  

Next, a second temporary table is created that adds lagged values for the customer identifier, call timestamp, and session identifier, effectively capturing the three most recent prior calls for each customer ordered by time.  

Finally, the procedure evaluates these lagged values to detect cases where a customer has placed three previous outbound calls within a rolling 30‑day window that have not already been logged as exceptions. For each qualifying case, it inserts a record into a target exception table, populating fields such as the exception identifier, call reference, customer and client keys, source system, call date and time, dialed number, call duration, client hierarchy, and the session identifiers and timestamps of the three preceding calls together with the day differences between them. This process produces a set of exception records highlighting potential TCPA‑related calling patterns for further review or reporting.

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
    PROC["usp_RPT_TCPA_30_Day_Excpt_1"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDialerResult")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDialerServiceType")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimDialerTransactionType")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.RPT_TCPA_excpt_auto_svc")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDialerResult |
| DW_MSTR_DM.dbo.DimDialerServiceType |
| DW_MSTR_DM.dbo.DimDialerTransactionType |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.RPT_TCPA_excpt_auto_svc | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
