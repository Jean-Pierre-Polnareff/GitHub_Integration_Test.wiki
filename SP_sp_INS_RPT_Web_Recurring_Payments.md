# sp_INS_RPT_Web_Recurring_Payments

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_RPT_Web_Recurring_Payments |

---

## Description

The stored procedure refreshes a reporting table with recurring payment activity from a web‑based waterfall metrics source. It first determines a date window, defaulting to the last seven days when no date is supplied, and removes any existing rows in the target table that fall within that window to ensure a clean slate. Next, it extracts all rows flagged as recurring submissions from the source table for the same date range and stores them in a temporary set. To enrich these rows, the procedure looks up each customer’s initial balance from either a dimension customer table or an outstanding balance fact table, using the customer and source system keys, and assigns a default balance when no value is found. It then identifies the payment method associated with each session by examining the metric sequence and lagging the key values, retaining only those where the preceding metric indicates a recurring submission. Finally, the procedure inserts the combined data—including the original metrics, derived balance, payment amount, and payment method—into the reporting table, filtering to keep only records where a payment series start date is present or a non‑zero payment amount exists. A static label is applied to indicate the minimum‑payment tier, reflecting a recent policy change. The operation concludes after the insert completes.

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
    PROC["sp_INS_RPT_Web_Recurring_Payments"]
    SRC1[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Web_Portal_Recurring_Payments")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Web_Portal_Recurring_Payments | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
