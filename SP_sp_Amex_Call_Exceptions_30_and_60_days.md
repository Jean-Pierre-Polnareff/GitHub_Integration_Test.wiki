# sp_Amex_Call_Exceptions_30_and_60_days

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_Amex_Call_Exceptions_30_and_60_days |

---

## Description

The stored procedure begins by initializing several variables that will be used to compose an email notification. It then creates a temporary result set by querying call detail records from two different client identifiers, applying filters that restrict the data to a specific client name, exclude deactivated records, limit the call date to the previous day, and ensure the call falls within either a 30‑day or 60‑day window relative to the placement date. Records with certain SMS result codes are omitted. The two filtered queries are combined using a UNION ALL operation and the combined set is inserted into a temporary table.

After the data collection, the procedure checks whether the temporary table contains any rows. Based on this check, it sets a flag indicating whether the query output should be attached as a file, constructs a date‑based suffix for the attachment name, and builds an email subject line that references the two client codes and the relevant date. It also crafts the email body, choosing one message when exceptions are found and another when none exist.

If rows are present, the procedure assembles a dynamic SQL query that reproduces the same data selection, casts all columns to character format, adds a header row, and orders the output. If no rows exist, the query is set to return an empty string. Finally, the procedure invokes the database mail component, supplying the previously built subject, body, query, attachment flag, and file name, thereby sending the email with or without the CSV attachment. Any error encountered during execution is captured in a CATCH block, where an error message is constructed and raised.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @ErrorMessage | VARCHAR(MAX) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_Amex_Call_Exceptions_30_and_60_days"]
    SRC1[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC2[("dw_mstr_dm.dbo.vwCA_DimCustomer")] --> PROC
    SRC3[("dw_mstr_dm.dbo.vwCA_RadiusCall")] --> PROC
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.FactCustomerCall |
| dw_mstr_dm.dbo.vwCA_DimCustomer |
| dw_mstr_dm.dbo.vwCA_RadiusCall |

---

## Write Tables

_No write tables._

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
