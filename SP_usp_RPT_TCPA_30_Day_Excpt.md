# usp_RPT_TCPA_30_Day_Excpt

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_TCPA_30_Day_Excpt |

---

## Description

The stored procedure identifies outbound customer calls that may constitute a TCPA violation by detecting three or more automated service calls placed to the same customer within a 30‑day window. It begins by gathering call records from the fact table for the past sixty days, limiting the data to outbound calls associated with either a UA‑type dialer service or a specific call‑center name, and excluding any calls flagged as SMS, text, or “No Answer.” The procedure enriches these records with dimensions such as customer, client, source system, and dialer details, storing the result in a temporary table.

Next, it creates another temporary table that adds lagged values for the customer key, session identifier, and call start time, effectively retrieving the three most recent preceding calls for each customer ordered by time. Using these lagged columns, the procedure calculates the day differences between the current call and each of the three prior calls.

Finally, it inserts rows into a reporting table when the current call shares the same customer key as the three lagged calls, each of those prior calls occurred fewer than thirty days before the current call, and an identical record does not already exist in the target table. The insert captures key identifiers, timestamps, call duration, and client hierarchy, providing a snapshot of potential TCPA exceptions for further review or alerting. The procedure concludes after the insert operation.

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
    PROC["usp_RPT_TCPA_30_Day_Excpt"]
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
