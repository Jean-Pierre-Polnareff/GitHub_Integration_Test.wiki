# usp_Insert_RPT_Postdate_25Mth_USBank_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_Postdate_25Mth_USBank_1 |

---

## Description

The stored procedure prepares a report that summarizes post‑dated payment promises for a specific set of USBank client streams. It begins by generating a list of the most recent 25 calendar months to define the reporting window. Using this window, it extracts promise records from the customer post‑dates table, joining them to client, stream, customer, and outstanding balance information to compute the promise amount, associated balances, and other relevant attributes for each month. The promises are then aggregated per customer and pivot‑transformed so that each of the 25 months becomes a separate column containing the summed promise amount, with an additional column capturing amounts beyond the 25‑month horizon.  

Next, the procedure looks at payment fact data since January 1 2016 to count how many payments have been made on these post‑dated accounts, excluding certain payment types, and combines this count with the remaining promise count to derive total promises taken and remaining.  

Finally, it aggregates the pivoted promise amounts, balances, and payment counts by client identifier, calculating totals for the number of accounts, current balance, promises taken, promises remaining, and monthly promise sums for each of the 25 months plus an over‑25‑months bucket. The result set is inserted into a reporting table after truncating it, providing a refreshed snapshot of USBank’s post‑dated promise activity for downstream analysis.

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
    PROC["usp_Insert_RPT_Postdate_25Mth_USBank_1"]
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
