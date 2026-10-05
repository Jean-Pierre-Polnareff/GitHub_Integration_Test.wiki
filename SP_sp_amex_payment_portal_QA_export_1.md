# sp_amex_payment_portal_QA_export_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_amex_payment_portal_QA_export_1 |

---

## Description

This stored procedure automates the generation and distribution of a daily payment‑portal quality‑assurance report for AMEX Latitude transactions. It first determines the appropriate date range: if the run day is Monday it looks back three days to capture Friday‑through‑Sunday activity, otherwise it uses the prior day. The procedure then extracts relevant records from a metrics table, filtering for specific payment‑submission keys and joining auxiliary data to infer the payment method used. The result set is placed into a temporary table for further processing.

Next, the procedure checks whether any data were returned. Based on the presence of rows and, specifically, whether any rows correspond to program enrollment, it constructs an email subject line that includes the date range and a body that either confirms the attachment, notes missing enrollment data, or indicates no data at all. Simultaneously, it builds a SQL query that, when executed, produces a CSV‑formatted output with a header row and a descriptive footer line detailing the applied filters.

If the execution day is a weekday (excluding Saturday and Sunday), the procedure invokes the Database Mail component to send the assembled message to a predefined list of recipients, attaching the CSV file when data exist. On weekend days, it simply returns the temporary table’s contents as a result set instead of sending mail. Throughout, any errors are caught, formatted with server and object context, and re‑raised to alert callers of failure conditions. Overall, the routine encapsulates data retrieval, conditional formatting, and automated email distribution for the AMEX payment portal QA report.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @subject1 | VARCHAR(MAX) | INPUT |
| @body1 | VARCHAR(MAX) | INPUT |
| @mmdd | CHAR(50) | INPUT |
| @query1 | VARCHAR(MAX) | INPUT |
| @attach_query_result_as_file1 | INT | INPUT |
| @attachment | VARCHAR(MAX) | INPUT |
| @week_day | VARCHAR(10) | INPUT |
| @start_date | DATE | INPUT |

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
    PROC["sp_amex_payment_portal_QA_export_1"]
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
