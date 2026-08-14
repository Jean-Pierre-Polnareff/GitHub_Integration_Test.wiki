# usp_insert_RPT_client_CAM_digital

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_insert_RPT_client_CAM_digital |

---

## Description

The stored procedure prepares and distributes a monthly digital‑activity report for Crown Asset Management. It first determines the date range for the previous calendar month and builds a formatted file name for the output CSV. It then pulls a list of customer identifiers from an external system via a linked‑server query and stores them in a temporary table. Using dimension tables, it enriches this list with client‑stream and location details for the Crown Asset stream.

Next, the procedure extracts email‑related events from a fact table, filtering for specific event types (delivery, bounce, open, click, unsubscribe) that occurred within the target month, and joins the results to the customer list and dimension data to produce a temporary email activity set. A static mapping table translates raw SMS result codes into standardized direction and outcome values. Similarly, it pulls call‑center records that represent SMS or text interactions, filters them to the same month, normalizes account numbers, and links them to the customer and dimension data.

The procedure then clears a target logging table and inserts a union of the email and SMS records, mapping each to common columns such as Crown ID, timestamp, direction, category, sub‑category, contact information, and result status. After the data is staged, it exports the contents of a predefined view to a CSV file using BCP, transfers the file to an SFTP server with WinSCP, moves the file to an archive folder, and finally sends a notification email to designated stakeholders confirming the report’s availability. Error handling captures any exceptions and re‑raises them with contextual information.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @startdate | DATE |
| @enddate | DATE |
| @monthname | VARCHAR(20) |
| @ErrorMessage | VARCHAR(MAX) |
| @vFeed | VARCHAR(1000) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_insert_RPT_client_CAM_digital"]
    SRC1[("CLIENT_ANALYTICS.dbo.vw_CAM_Digital_Report")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.Dimclient")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.Radius_EmailReportData")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.TimeZoneByState")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.dimcustomer")] --> PROC
    SRC9[("SQLUser.ARACCOUNT")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Client_CAM_Monthly_Email_SMS_Log")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.vw_CAM_Digital_Report |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.Dimclient |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.Radius_EmailReportData |
| DW_MSTR_DM.dbo.TimeZoneByState |
| DW_MSTR_DM.dbo.dimcustomer |
| SQLUser.ARACCOUNT |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Client_CAM_Monthly_Email_SMS_Log | INSERT, TRUNCATE |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
