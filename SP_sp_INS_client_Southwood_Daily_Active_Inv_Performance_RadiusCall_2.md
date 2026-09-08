# sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall_2 |

---

## Description

This stored procedure populates daily performance metrics for the Southwood client's active inventory by aggregating account, communication, and payment data. It begins by setting default date ranges (yesterday to today) if parameters are null, then clears existing report data for the start date. The procedure extracts account information from a third-party CRM system to map original account numbers. It builds a dataset of active customer accounts filtered by client, list date, cancellation status, and status code, adding computed fields for account age brackets and balance groups. 

The core logic processes multiple interaction channels: 
- Radius call data is filtered by service types and joined to account data to count total calls, SMS, and RPC (Right Party Contact) events broken down by channel (SMS, email, letter).
- Letter counts are derived from fact tables using mail date ranges.
- Email activity is tracked via event data for 'EMAIL_SENT' events within the date window.
- Payment metrics include transaction counts, unique payers, and total payment amounts, excluding adjustments and specific payment types.

Aggregations occur at multiple stages: first by account characteristics (source, client, age/balance groups, state), then by combining channel-specific metrics through left joins on shared keys. Final insertion into the report table sums all metrics grouped by date, organizational hierarchies, account age/balance segments, and customer state to provide a consolidated daily view of inventory performance across communication and payment activities for the Southwood client portfolio. The procedure uses temporary tables for intermediate processing and ensures data consistency by replacing the prior day's report.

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
    PROC["sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall_2"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.Radius_EmailReportData")] --> PROC
    SRC8[("SQLUser.ARACCOUNT")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Daily_RadiusCall")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.Radius_EmailReportData |
| SQLUser.ARACCOUNT |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Daily_RadiusCall | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
