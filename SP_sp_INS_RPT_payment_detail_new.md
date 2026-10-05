# sp_INS_RPT_payment_detail_new

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_RPT_payment_detail_new |

---

## Description

The stored procedure refreshes a reporting table that stores detailed payment information. It begins by determining a cutoff date that is seven days prior to the current date and removes any existing rows in the target table whose payment date falls on or after that cutoff, ensuring a clean slate for the recent period. Next, it builds a temporary result set by combining payment data from two distinct source groups. The first group extracts FACS‑related payments, joining several dimension tables to enrich each payment with customer, client, employee, and stream attributes, and derives additional fields such as a readable payment‑type description, age‑based buckets for charge‑off and list dates, a flag indicating whether the payment is the first for a customer, and various USB‑related identifiers. The second group pulls non‑FACS payments from a fact table, performing analogous joins to dimension tables and computing the same derived columns, while also handling payment‑type categorization and first‑payment flags. The two result sets are united using a UNION ALL operation. Finally, the procedure inserts the combined set of transformed payment records into the reporting table, thereby providing an up‑to‑date, consolidated view of payment activity for the last seven days. Permissions are subsequently granted to several roles or users to execute, alter, and view the definition of the procedure.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @maxdt | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_INS_RPT_payment_detail_new"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimPaymentTransactionStatus")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FIRST_PAYMENT")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.LU_CLIENT")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.LU_EMPLOYEE")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.PAYMENT_FACT")] --> PROC
    SRC15[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC16[("DW_MSTR_DM.dbo.USBankRetail_Codes")] --> PROC
    SRC17[("dw_mstr_dm.dbo.DeskLocation")] --> PROC
    SRC18[("dw_mstr_dm.dbo.TblDeptLocation")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_payment_detail")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimPaymentTransactionStatus |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FIRST_PAYMENT |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.LU_CLIENT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.LU_EMPLOYEE |
| DW_MSTR_DM.dbo.PAYMENT_FACT |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.USBankRetail_Codes |
| dw_mstr_dm.dbo.DeskLocation |
| dw_mstr_dm.dbo.TblDeptLocation |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_payment_detail | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
