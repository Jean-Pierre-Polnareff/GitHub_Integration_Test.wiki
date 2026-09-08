# sp_INS_client_Southwood_Daily_Active_Inv_Performance

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_client_Southwood_Daily_Active_Inv_Performance |

---

## Description

This stored procedure generates a daily performance summary for the Southwood client’s active inventory. It begins by accepting optional start and end date parameters, defaulting to yesterday and today if none are supplied. The procedure first removes any existing report rows for the start date to ensure a clean slate. It then constructs a temporary set of active customer records based on list dates, cancellation status, and specific client identifiers, enriching each record with age‑since‑listing and balance‑group classifications.

Using this active customer base, the procedure builds several additional temporary tables that capture various interaction metrics within the date range: outbound and inbound calls (including connected and RPC classifications), SMS messages, letters sent, email transmissions, and payment activity. Each of these tables aggregates counts, distinct customer counts, and, where applicable, monetary totals, and is indexed to facilitate efficient joins.

Finally, the procedure combines the aggregated metrics from all temporary tables, grouping them by date, source system, client hierarchy, balance group, listing age bracket, and customer state. The summed results—covering account numbers, total balances, call volumes, letter and email counts, payment amounts, and payer statistics—are inserted into a permanent reporting table, providing a consolidated view of the client’s daily active inventory performance.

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
    PROC["sp_INS_client_Southwood_Daily_Active_Inv_Performance"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.Radius_EmailReportData")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Daily")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.Radius_EmailReportData |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Daily | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
