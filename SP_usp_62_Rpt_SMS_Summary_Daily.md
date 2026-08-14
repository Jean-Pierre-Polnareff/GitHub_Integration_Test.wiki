# usp_62_Rpt_SMS_Summary_Daily

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_62_Rpt_SMS_Summary_Daily |

---

## Description

The stored procedure begins by ensuring that any extra row‑count messages are suppressed and then determines the most recent date present in a fact table that stores live vox SMS summary information. This date is used as the filter for the subsequent data extraction steps.

A temporary work table is created (or recreated if it already exists) to hold the aggregated daily SMS metrics. The procedure gathers data from two distinct sources. The first source pulls call‑detail records, counts specific livevox result categories to compute totals for dialed, connected, and stop actions, and initializes other metric columns to zero. The second source reads from the fact live vox SMS summary table, aggregating total calls, RPCs, payments, and payment amounts, while zeroing out the dial‑related columns. The two result sets are combined with a UNION ALL operation, grouped by date, service identifier, call center, campaign name, campaign type, and site.

After the temporary table is populated, the procedure removes any existing rows in the target reporting table for the determined date or later, then inserts the freshly computed aggregates from the temporary table into the reporting table.

Next, the procedure calculates the number of rows inserted, builds an email subject and body that include the processed date and row count, and, if at least one row was processed, sends the notification via the configured database mail profile. This automates the daily refresh of the SMS summary report and informs stakeholders of its execution status.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @maxdate | DATETIME |
| @tab | CHAR(1) |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_62_Rpt_SMS_Summary_Daily"]
    SRC1[("CLIENT_ANALYTICS.dbo.DimServiceNames")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.FactLIveVoxSMSSummary")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Rpt_Daily_SMS_Summary")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.DimServiceNames |
| DW_MSTR_DM.dbo.FactLIveVoxSMSSummary |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Rpt_Daily_SMS_Summary | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
