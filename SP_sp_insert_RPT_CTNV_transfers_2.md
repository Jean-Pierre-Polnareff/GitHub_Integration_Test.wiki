# sp_insert_RPT_CTNV_transfers_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_CTNV_transfers_2 |

---

## Description

The procedure begins by setting the session to suppress row‑count messages. It then removes existing records from the reporting table that match a supplied date (or yesterday’s date if none is provided), ensuring a clean slate for the new data set.  

Next, a temporary collection of inbound call records is assembled. This collection pulls calls whose dialed area code corresponds to Connecticut or Nevada, whose call date equals the target date, and whose dialer result indicates a transfer while excluding any service labeled with “HTI”. Relevant details such as the state derived from the area code, session identifier, customer and client identifiers, phone number, call‑center name, service name, dialer outcome, call start time, and call date are stored.  

A second temporary set is built by linking the inbound records to subsequent outbound calls that share the same dialed phone number but have a different session identifier and occur within five minutes after the inbound call start time, again restricting to non‑HTI services. This captures the transfer leg of the interaction.  

Finally, the procedure inserts a combined view of the inbound and transfer legs into the reporting table, augmenting each row with the current timestamp to record when the insertion occurred. The overall effect is to refresh the reporting table with the most recent transfer‑related call activity for the specified date range.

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
    PROC["sp_insert_RPT_CTNV_transfers_2"]
    SRC1[("DW_MSTR_DM.dbo.DimCrmService")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDialerCallCenter")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimDialerResult")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.dimdate")] --> PROC
    SRC8[("dw_mstr_dm.dbo.FactCustomerCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_CTNV_transfers")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimCrmService |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimDialerCallCenter |
| DW_MSTR_DM.dbo.DimDialerResult |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.dimdate |
| dw_mstr_dm.dbo.FactCustomerCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_CTNV_transfers | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
