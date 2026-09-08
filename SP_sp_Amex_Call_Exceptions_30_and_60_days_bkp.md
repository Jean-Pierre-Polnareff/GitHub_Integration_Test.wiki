# sp_Amex_Call_Exceptions_30_and_60_days_bkp

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_Amex_Call_Exceptions_30_and_60_days_bkp |

---

## Description

The stored procedure is designed to generate a daily report of call activity that meets specific timing and client criteria, then communicate the results via email. It begins by attempting to collect call records for two distinct client identifiers, filtering for calls that occurred on the previous business day and that fall within either a 30‑day or 60‑day window from the customer’s placement date. Records indicating certain SMS outcomes are excluded, and the query combines the two filtered sets into a temporary result set. After the data gathering step, the procedure evaluates whether any rows were retrieved. If data exist, it prepares an email notifying the recipient that an attachment containing the detailed call information is included; otherwise, it prepares a notification stating that no exceptions were found. When data are present, the procedure constructs a query that outputs the call data with column headers formatted as comma‑separated values, which is then attached to the email. The email is sent using the database mail facility with a predefined profile, addressing a specific set of recipients and copying additional parties. Throughout the process, any errors that occur are caught, formatted with server and procedure context, and raised to notify the caller of the failure. This routine therefore automates the extraction, conditional formatting, and distribution of a daily call‑exception report for the specified clients.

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
    PROC["sp_Amex_Call_Exceptions_30_and_60_days_bkp"]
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
