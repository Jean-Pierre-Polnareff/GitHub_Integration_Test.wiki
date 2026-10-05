# usp_RptART_MTDDailyProduction

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RptART_MTDDailyProduction |

---

## Description

This stored procedure populates a reporting table that summarizes daily call activity for a given month, feeding an Excel dashboard used for performance monitoring. It begins by setting up error handling and initializing control values, including a start date that defaults to the first day of the previous month if no date is supplied and an end date that marks the first day of the following month. Inside a TRY block, the procedure first removes any existing rows from the target table to ensure a clean slate. It then extracts detailed call records from the fact table, joining them to customer, date, client‑stream, and employee lookup tables to enrich the data with attributes such as client identifier, stream classification, department, and the calendar month associated with the customer list date. The query filters records to those whose call timestamp falls within the calculated month window. Aggregation is performed at the granularity of client, stream, employee, throwing agent, department, call date, month date, and call‑pool, producing counts for total calls, manual versus dialer versus inbound calls, corresponding connect counts, RPC (right party contact) totals broken down by call type, adjusted RPC indicators, promise‑related metrics (promise count, promised amount, kept promise count and amount), and other call‑type specific tallies. The resulting rows are inserted into the reporting table, and a message indicating the number of rows inserted is returned. If any step fails, control passes to the CATCH block, where error details are captured, formatted, and raised as a custom error, while the procedure returns a failure code. Finally, the procedure exits with a return code indicating success or failure.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @SpName | VARCHAR(60) |
| @ErrNum | INT |
| @ErrMsg | VARCHAR(MAX) |
| @LineNum | INT |
| @ErrorMessage | VARCHAR(MAX) |
| @Sp_ReturnCode | INT |
| @Step | VARCHAR(150) |
| @CurrentDateTime | DATETIME |
| @StartDate | DATETIME |
| @EndDate | DATETIME |
| @RecordCountMessage | VARCHAR(512) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_RptART_MTDDailyProduction"]
    SRC1[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.LU_EMPLOYEE")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("DW_MSTR_DM.dbo.TblRptART_MTDDailyProduction")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.LU_EMPLOYEE |
| DW_MSTR_DM.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| DW_MSTR_DM.dbo.TblRptART_MTDDailyProduction | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
