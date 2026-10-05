# sp_ins_RPT_calls_for_callminer

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_RPT_calls_for_callminer |

---

## Description

The stored procedure maintains a reporting table that captures call‑center interactions meeting a minimum duration threshold. It begins by purging records older than a defined retention window to keep the table current. Then it gathers two sets of call data: one for non‑FACS sources and another for FACS sources, each filtered to include only calls lasting at least thirty seconds that occurred within a recent period.

For each call set, the procedure determines the most recent right‑party contact (RPC) date, checks whether an email was sent prior to the call, identifies the latest letter mailed before the call, and retrieves the most recent payment information—including amount, type, and whether the payment occurred on the same day as the call. It also pulls client‑level details such as product type, creditor name, status code, current balance, age estimate, and phone status flag.

All of these derived fields are assembled into a unified result set and inserted into the target reporting table. Separate processing streams for non‑FACS and FACS calls ensure that source‑specific attributes are correctly mapped before insertion. The overall effect is to refresh the reporting table with a snapshot of qualifying calls enriched with contextual communication, payment, and customer information for downstream analysis.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @call_date | DATETIME |
| @last24month | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_ins_RPT_calls_for_callminer"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_payment_detail")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.CUST_PHONE_HIST")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimCustomerEmail")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.LETTER_FACT")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.factcustomerletter")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_calls_for_callminer")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_payment_detail |
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.CUST_PHONE_HIST |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerEmail |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.LETTER_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.RadiusPhone |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.factcustomerletter |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_calls_for_callminer | DELETE, INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
