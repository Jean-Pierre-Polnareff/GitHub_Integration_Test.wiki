# sp_ins_rpt_Email_Spampage

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_rpt_Email_Spampage |

---

## Description

The stored procedure begins by creating temporary tables to hold subsets of email‑report data. First, it pulls all records marked as “Blocked” from a source table for a vendor pattern starting with “Rev” and for event dates ranging from the start of January 2023 up to yesterday, storing the relevant fields in a temporary table. Next, it creates another temporary table that captures the “EMAIL_SENT” events for the same set of GUIDs identified in the blocked‑email table, preserving only the GUID and the event date. A third temporary table is then built by joining the blocked‑email data with the sent‑email data on GUID and attaching dimensional information from client and customer lookup tables. During this join, the procedure derives several calculated columns: a standardized source‑system label, the start of the reporting week based on the spam date, the fiscal quarter, a formatted month‑end string, the current report date, and a constant spam count of one. It also determines the most recent report week across the assembled data.

After the temporary table is populated, the procedure truncates a target analytics table and inserts the transformed rows, adding an extra column that flags rows belonging to the latest week as “Current”. Finally, it counts the rows processed, composes a brief email message with the count and execution date, and sends the notification via Database Mail if any rows were inserted. The overall purpose is to refresh a summary of blocked email activity, enrich it with contextual attributes, persist it for reporting, and notify stakeholders of the update.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @mxrepwk | DATE |
| @tab | CHAR(1) |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_ins_rpt_Email_Spampage"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.Radius_EmailReportData")] --> PROC
    PROC --> TGT1[("CLient_Analytics.dbo.Rpt_Email_Spampage")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.Radius_EmailReportData |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLient_Analytics.dbo.Rpt_Email_Spampage | INSERT, TRUNCATE |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
