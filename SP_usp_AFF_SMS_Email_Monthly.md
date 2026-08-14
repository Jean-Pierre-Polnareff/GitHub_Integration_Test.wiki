# usp_AFF_SMS_Email_Monthly

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_AFF_SMS_Email_Monthly |

---

## Description

This stored procedure generates a monthly report combining SMS and email engagement metrics for specific client streams. It begins by calculating the date range for the previous calendar month. The procedure then processes SMS data by identifying relevant customers, counting sent SMS messages, delivery statuses, failures, and opt-outs within the date range. Simultaneously, it processes email data by aggregating sent emails, deliveries, bounces, opens, clicks, and opt-outs from email reporting tables. 

The core logic merges these datasets using client identifiers, ensuring all clients from the specified streams are included even if they lack activity in one channel. Metrics are standardized with zero replacements for missing values, and a formatted month-year label is added. 

After data consolidation, the procedure checks for the presence of any meaningful email or SMS activity. If neither channel shows activity, it skips file export and logs a message. If activity exists in either channel, it exports the combined dataset to a CSV file on a network share. The export includes a header row and uses BCP for efficient file generation. 

Throughout, the procedure implements conditional alerting: if zero activity is detected for email or SMS individually, it triggers targeted email notifications to a designated administrator. This ensures stakeholders are immediately informed of data gaps while maintaining automated report generation when valid data is present. The design prioritizes timely delivery of consolidated communication channel performance insights for operational monitoring.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @startdate | DATE |
| @enddate | DATE |
| @EmailDataExists | INT |
| @DestinationFilePath | VARCHAR(1000) |
| @vBCPData | VARCHAR(8000) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_AFF_SMS_Email_Monthly"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_detail")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.dimclient")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.dimcustomer")] --> PROC
    SRC6[("dw_mstr_dm.dbo.Radius_EmailReportData")] --> PROC
    SRC7[("dw_mstr_dm.dbo.dimdialerresult")] --> PROC
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_detail |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.dimclient |
| DW_MSTR_DM.dbo.dimcustomer |
| dw_mstr_dm.dbo.Radius_EmailReportData |
| dw_mstr_dm.dbo.dimdialerresult |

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
