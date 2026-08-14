# sp_SFTP_Monthly_RPT_client_Amex_digital_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_SFTP_Monthly_RPT_client_Amex_digital_1 |

---

## Description

This stored procedure automates the generation, compression, transfer, and notification of a monthly Amex Digital report. It begins by constructing a file name for a CSV export based on the previous month’s date, then uses the bcp utility to extract data from a designated view and write it to that CSV file. The CSV is subsequently compressed into a ZIP archive using 7‑Zip. The resulting archive is transferred to a remote SFTP server via a WinSCP command line session, after which the archive is moved to an local archive folder for retention. Finally, the procedure composes an email that includes the report’s time period and the name of the uploaded ZIP file, and sends it to a predefined list of recipients using Database Mail. Throughout the process, any errors are captured in a TRY…CATCH block, where the error details are assembled into a message and re‑raised to alert the caller of a failure. This end‑to‑end workflow ensures the report is produced, packaged, delivered, and logged each month with minimal manual intervention.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @ErrorMessage | VARCHAR(MAX) |
| @vFeed | VARCHAR(1000) |
| @vZipped | VARCHAR(1000) |
| @vBCP | VARCHAR(8000) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_SFTP_Monthly_RPT_client_Amex_digital_1"]
    SRC1[("CLIENT_ANALYTICS.dbo.vw_Amex_Digital_Report")] --> PROC
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.vw_Amex_Digital_Report |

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
