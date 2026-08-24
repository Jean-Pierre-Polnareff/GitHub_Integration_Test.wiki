# sp_insert_RPT_CTNV_transfers_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_CTNV_transfers_1 |

---

## Description

The stored procedure begins by setting the session to suppress row‑count messages. It then removes existing rows from a reporting table that match a specified date—if no date is supplied, it defaults to the previous day's date. After cleaning the target table, the procedure creates two temporary result sets.  

First, it defines a small lookup that maps a set of area codes to their respective state abbreviations (Connecticut and Nevada). Using this lookup, it joins fact call records with date, call‑center, service, dialer‑result, and customer dimension tables to extract a collection of inbound calls that occurred on the target date, resulted in a transfer, and were not associated with a particular service type. The relevant columns—such as the state derived from the area code, session identifier, customer and client identifiers, dialed number, call‑center name, service name, dialer result, call start time, and call date—are placed into the first temporary table.  

Next, the procedure joins the first temporary set back to the fact call table to locate a second call made from the same dialed number within five minutes of the first call, representing the transfer leg. It captures the session identifier, start time, and service details of this subsequent call, again excluding the specific service type, and stores the result in a second temporary table.  

Finally, it inserts a combined view of the inbound call data and, where available, the corresponding transfer‑leg data into the reporting table, adding a timestamp to record when the insert occurred. This process refreshes the transfer report for the chosen date with the most recent call activity.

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
    PROC["sp_insert_RPT_CTNV_transfers_1"]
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
