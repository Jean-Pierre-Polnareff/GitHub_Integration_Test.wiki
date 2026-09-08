# sp_ins_Client_USBank_Vendor_Pay

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_Client_USBank_Vendor_Pay |

---

## Description

The procedure prepares a monthly summary of client‑level activity for a set of USBank‑related vendors. It first establishes the reporting window – the most recent completed month and the preceding twelve‑month period – and then builds a series of temporary result sets.  

The first set extracts placement records that fall within the window, capturing the start of the placement month, client and customer identifiers, cancellation details, any SIF‑related amount, and balance information. A second set gathers the payment amounts applied to those placements, excluding certain transaction types. A third set determines the latest import dates for post‑date history, while a fourth set pulls the promise‑payment figures tied to those import dates.  

From these base tables, the procedure derives several aggregated summaries: total placement count and amount per month and client, counts and totals of promise payments for customers with null SIF amounts, counts and totals of SIF amounts, and counts and totals of balance‑in‑flight amounts derived from payments where the principal balance is zero.  

Finally, it truncates the target table Client_USBank_Vendor_Pay and inserts a consolidated row for each month‑client combination, joining the aggregates with client‑stream metadata to provide placement, promise‑payment, SIF, and BIF metrics alongside parent and stream descriptors. The result is a ready‑to‑report snapshot of vendor‑specific activity over the defined period.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @dDateRangeEnd | DATE |
| @dDateRangeEndPDH | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_ins_Client_USBank_Vendor_Pay"]
    SRC1[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.PAYMENT_FACT")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.TBL_Customer_PostDates_HISTORY")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("dbo.Client_USBank_Vendor_Pay")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.PAYMENT_FACT |
| DW_MSTR_DM.dbo.TBL_Customer_PostDates_HISTORY |
| DW_MSTR_DM.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| dbo.Client_USBank_Vendor_Pay | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
