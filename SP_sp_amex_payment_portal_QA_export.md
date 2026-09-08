# sp_amex_payment_portal_QA_export

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_amex_payment_portal_QA_export |

---

## Description

The stored procedure is designed to generate a daily quality‑assurance export of payment‑portal activity for the AMEX Latitude source system and to distribute the results via email. It first determines the appropriate date range: for most days it uses the previous day, but when the run occurs on a Monday it expands the range to cover the three preceding days (Friday through Sunday). Using that range, it queries a metrics table, joining payment‑method information to core transaction records for a set of specific event keys, and stores the intermediate result in a temporary table.

Next, the procedure checks whether any rows were returned. If data exist, it prepares an email subject that includes the date range, constructs a body that varies depending on whether the dataset contains program‑enrollment records, and builds a dynamic SQL query that produces a CSV‑formatted output with a header row, the data rows, and a summary line describing the applied filters. If no data are found, the body simply states that no data were available for the period.

On weekdays (excluding Saturday and Sunday), the procedure invokes the database mail service to send the constructed message, attaching the CSV file when data are present and omitting the attachment when the result set is empty. On weekends, instead of sending email, it returns the temporary table’s contents as a result set. Throughout execution, any errors are caught, formatted with server, database, and procedure information, and re‑raised to notify the caller. This automation provides a consistent, scheduled report of AMEX Latitude payment‑portal activity for stakeholders.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @ErrorMessage | VARCHAR(MAX) |
| @subject1 | VARCHAR(MAX) |
| @body1 | VARCHAR(MAX) |
| @mmdd | CHAR(50) |
| @query1 | VARCHAR(MAX) |
| @attach_query_result_as_file1 | INT |
| @attachment | VARCHAR(MAX) |
| @week_day | VARCHAR(10) |
| @start_date | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_amex_payment_portal_QA_export"]
    SRC1[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |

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
