# sp_SFTP_Monthly_RPT_client_Amex_digital

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_SFTP_Monthly_RPT_client_Amex_digital |

---

## Description

This stored procedure automates the generation, compression, transfer, and notification of a monthly American Express digital report. It begins by constructing file paths for a CSV export and a corresponding ZIP archive, using the current date to determine the target month (the previous month relative to execution). The procedure then extracts data from a predefined view, ordering the results, and writes the output to a CSV file via the BCP utility. Following the export, it invokes 7‑Zip to compress the CSV into a ZIP archive stored in a designated folder. The compressed file is subsequently transferred to a remote SFTP server using WinSCP, with specific connection details and host‑key verification. After a successful upload, the procedure moves the ZIP file to an archive directory for retention. Finally, it assembles an email notification that includes the report’s month and the name of the uploaded ZIP file, and sends it to a predefined list of recipients through Database Mail. Error handling is implemented with a TRY…CATCH block; if any step fails, the procedure captures the error, builds a descriptive message containing server, database, and object information, and raises it to the caller. Overall, the routine provides an end‑to‑end pipeline for producing, securing, delivering, and reporting on the monthly Amex digital dataset.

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
    PROC["sp_SFTP_Monthly_RPT_client_Amex_digital"]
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
