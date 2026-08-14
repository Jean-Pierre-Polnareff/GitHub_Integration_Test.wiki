# sp_SMPROD_Daily_Email_Activity

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_SMPROD_Daily_Email_Activity |

---

## Description

The stored procedure prepares a daily summary of email activity for the SMPROD CRM system and delivers it via email. It first determines the date range covering the previous calendar day, then queries a reporting table to gather metrics such as requests sent, deliveries, opens, bounces, and clicks, filtering out test records and aggregating the data by date, client, and client identifier. The aggregated results are stored in a temporary table for further use.  

Next, the procedure constructs an HTML‑formatted message that includes a styled table displaying the summary data. It builds the table header, loops through the temporary table to add each row with appropriate formatting, and then closes the HTML structure.  

Finally, the procedure uses the Database Mail feature to send the email. The message body contains the HTML table, while the same query results are attached as a CSV file with a dynamically generated filename based on the prior day’s date. The email is sent from a designated profile to a set of recipients, with CCs, a subject line indicating the date of the report, and options to include column headers and use tab delimiters in the attachment. This automation provides stakeholders with a timely, readable snapshot and a downloadable file of the SMPROD email activity for the previous day.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @startDate | DATE |
| @endDate | DATE |
| @subject | VARCHAR(MAX) |
| @style | NVARCHAR(MAX) |
| @tableHTML | NVARCHAR(MAX) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_SMPROD_Daily_Email_Activity"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_email_guid")] --> PROC
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_email_guid |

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
