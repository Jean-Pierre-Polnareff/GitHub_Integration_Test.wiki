# sp_INS_client_Southwood_Daily_Active_Inv_Performance_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_client_Southwood_Daily_Active_Inv_Performance_1 |

---

## Description

This stored procedure refreshes a daily performance snapshot for the Southwood client within the analytics database. It first determines the date range to process, using supplied parameters or defaulting to yesterday and today, then removes any existing rows for the start date to avoid duplication. The procedure builds a working set of accounts that were active during the period by pulling customer and client information, applying filters for list status, cancellation dates, and specific client identifiers, and enriching each record with derived attributes such as account age and balance tier. Separate temporary aggregates are generated for various interaction types—phone calls (including connected and right‑party‑contact metrics), SMS, letters, emails, and payment activity—each summarizing counts, unique counts, and monetary totals where applicable. These aggregates are then joined together on the common dimensional keys (date, source system, client hierarchy, age group, balance tier, and customer state) to produce a unified view of account volumes and engagement metrics. Finally, the procedure inserts the rolled‑up results into a reporting table, providing a consolidated daily summary of account counts, balances, communication volumes, and payment performance for the Southwood client. This enables downstream reporting and trend analysis of the client’s active inventory and outreach effectiveness.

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
    PROC["sp_INS_client_Southwood_Daily_Active_Inv_Performance_1"]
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
