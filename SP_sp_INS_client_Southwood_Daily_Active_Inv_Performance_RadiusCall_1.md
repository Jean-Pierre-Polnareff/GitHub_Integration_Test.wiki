# sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall_1 |

---

## Description

This stored procedure generates a daily performance report for the Southwood client by consolidating various interaction and financial metrics from multiple source systems. It first establishes a date range, defaulting to yesterday and today if no parameters are supplied, and clears any existing report data for the start date. The procedure then extracts account information from an external CRM system to map original account numbers. Using this foundation, it builds a set of active customer records that meet specific criteria such as list date boundaries, cancellation status, and exclusion of deactivated accounts.

From this active customer base, the procedure derives several temporary tables that capture call and SMS activity, email events, letter mailings, and payment transactions, each filtered to the defined date window and linked back to the customer records via surrogate keys. It aggregates these interactions by dimensions such as source system, client hierarchy, list age, balance group, and customer state, calculating counts of calls, RPCs, SMS, emails, letters, and unique occurrences, as well as sums of payment amounts and payer counts.

Finally, the procedure combines all aggregated metrics into a unified result set, inserting the summarized daily performance figures into a reporting table for downstream analysis and monitoring. This enables the client to track engagement effectiveness and financial outcomes across communication channels on a daily basis.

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
    PROC["sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall_1"]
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
