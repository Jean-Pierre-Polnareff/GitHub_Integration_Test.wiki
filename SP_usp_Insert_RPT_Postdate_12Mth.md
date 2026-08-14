# usp_Insert_RPT_Postdate_12Mth

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_Postdate_12Mth |

---

## Description

The stored procedure prepares a twelve‑month post‑date report by first identifying the most recent thirteen months from a date dimension table. It then gathers promise‑to‑pay data from two separate source systems—one representing FACS records and the other representing all other systems—joining customer, client stream, employee, and balance information to calculate the current balance, the month each promise is due, and the total amount promised for each month. These promise records are aggregated by customer and month, and a left join with the thirteen‑month list ensures that months without promises are represented as zero. The monthly totals are pivoted so that each month becomes its own column, producing a wide view of promised amounts across the thirteen‑month window.

Next, the procedure counts payments made since a fixed historic date for each customer, distinguishing between the two source systems to apply the appropriate payment fact table. These payment counts are combined with the summed promise counts to derive the total number of post‑date checks taken and the remaining promises.

Finally, the pivoted promise amounts, payment totals, and remaining promise counts are combined with customer‑level attributes such as name, status, list date, and commission. The result set is inserted into a reporting table after truncating any existing data, making the procedure suitable for scheduled refreshes of the post‑date twelve‑month snapshot.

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
    PROC["usp_Insert_RPT_Postdate_12Mth"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerPostdate")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.PAYMENT_FACT")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.TBL_Customer_PostDates")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Postdate_12Mth")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.FactCustomerPostdate |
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
| CLIENT_ANALYTICS.dbo.RPT_Postdate_12Mth | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
