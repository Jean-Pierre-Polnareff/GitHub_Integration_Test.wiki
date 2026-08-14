# usp_Insert_RPT_Postdate_12Mth_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_Postdate_12Mth_1 |

---

## Description

The stored procedure `dbo.usp_Insert_RPT_Postdate_12Mth` generates a comprehensive report of post-dated check (PDC) commitments for customer accounts over a 13-month window, aggregating data from multiple source systems (FACS and non-FACS) into a standardized format for CRM analytics. It begins by identifying the most recent 13 months using a date lookup table to establish a consistent reporting period.  

The procedure then processes PDC promise data separately for FACS and non-FACS systems. For FACS, it joins transactional tables to extract promise details, customer balances, and client stream information, grouping promises by month and calculating aggregate amounts. For non-FACS, it leverages dimensional models in the data warehouse, applying similar logic while filtering for active promises and valid payment dates. Both datasets are combined, capturing customer identifiers, current balances, status codes, and monthly promise amounts.  

Next, the data is pivoted to transform monthly promise amounts into individual columns (Month1 through Month13), with an additional column (Over13Mths) aggregating amounts beyond the 13-month window. Concurrently, historical payment data since January 1, 2016 is analyzed to count completed payments per customer, excluding specific payment types. This payment count is merged with the PDC promise data to compute metrics like total promises taken (payments made plus remaining promises) and outstanding PDC commitments.  

Finally, the procedure consolidates all elements—customer details, current balances, status, commission, list date, PDC metrics, and monthly promise amounts—into a unified result set. This set truncates and populates the target reporting table `CLIENT_ANALYTICS.dbo.RPT_Postdate_12Mth`, providing a structured snapshot of PDC obligations for analytical reporting and monitoring. The approach ensures cross-system consistency while accommodating future-dated commitments beyond the immediate 12-month horizon.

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
    PROC["usp_Insert_RPT_Postdate_12Mth_1"]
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
