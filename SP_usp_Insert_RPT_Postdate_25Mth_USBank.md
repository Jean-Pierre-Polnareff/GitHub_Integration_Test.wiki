# usp_Insert_RPT_Postdate_25Mth_USBank

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_Postdate_25Mth_USBank |

---

## Description

The procedure begins by establishing a set of the most recent twenty‑five calendar months, using the current date as the anchor point. It then gathers all promised post‑dated payment records for a defined group of USBank‑related client streams, joining each promise to customer, employee, balance and date information. For each promise it determines the month in which the payment is scheduled, calculates a sequential order for that month within the twenty‑five‑month window, and aggregates the payment amounts by customer and month.  

Next, the monthly aggregates are pivoted so that each month becomes its own column, producing a wide‑format view where each row holds the total promised amount for each of the twenty‑five months (with an additional column for any amounts that fall beyond the twenty‑five‑month range).  

A separate step looks at historical payment activity since a fixed start date, counting the number of payments that have actually been received for each customer, excluding certain payment types that indicate adjustments or failures. These counts are combined with the promised‑payment data to derive the total number of post‑dated payments taken and the number still remaining.  

Finally, the procedure aggregates the results by client identifier, summing balances, taken and remaining payment counts, and the monthly promised amounts. The aggregated summary is written to a reporting table in the CLIENT_ANALYTICS database, replacing any existing data for the USBank post‑date report. The overall effect is to provide a monthly‑by‑month view of expected and realized post‑dated payment values for the specified USBank client groups.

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
    PROC["usp_Insert_RPT_Postdate_25Mth_USBank"]
    SRC1[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.PAYMENT_FACT")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.TBL_Customer_PostDates")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Postdate_25Mth_USBank")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.PAYMENT_FACT |
| DW_MSTR_DM.dbo.TBL_Customer_PostDates |
| DW_MSTR_DM.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Postdate_25Mth_USBank | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
