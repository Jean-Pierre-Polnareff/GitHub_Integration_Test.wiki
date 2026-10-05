# sp_INS_client_Southwood_Report_Call_Activity_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_client_Southwood_Report_Call_Activity_2 |

---

## Description

This stored procedure automates the generation and distribution of a monthly call‑activity report for the Southwood client. It first determines a reporting window by calculating a start and end date relative to the current date. Using those dates, it extracts account information from an external CRM system, builds a consolidated list of phone numbers associated with each account, and pulls call‑detail records from an internal fact table for the specified period and service identifiers. The procedure joins the call data with the account and phone‑relationship tables, adds derived fields such as time zone and contact type, and removes duplicate sessions to keep one record per call. The cleaned records are inserted into a reporting table, and a count of the rows is captured. Next, the procedure copies an Excel template to a working folder, populates the template with the report data via an OPENROWSET query, and formats the output. Finally, if any rows were processed, it sends an email with the populated Excel file attached, a subject line indicating the reporting month, and a brief message summarizing the total number of calls included. The entire workflow runs without user intervention, delivering a timely, formatted report to the designated distribution list.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @Exe_Date | DATETIME |
| @Start_Date | DATETIME |
| @End_Date | DATETIME |
| @avFeedName | VARCHAR |
| @dtFeedDate | DATETIME |
| @vTemplate | VARCHAR(150) |
| @vSQL | VARCHAR(8000) |
| @vSubject | VARCHAR(500) |
| @vFile | VARCHAR(255) |
| @totcnt | VARCHAR |
| @tab | CHAR(1) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_INS_client_Southwood_Report_Call_Activity_2"]
    SRC1[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC3[("SQLUser.ARACCOUNT")] --> PROC
    SRC4[("SQLUser.ARENTITY")] --> PROC
    SRC5[("SQLUser.ARRELATIONSHIP")] --> PROC
    SRC6[("dbo.RPT_client_Southwood_Call_Activity")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Call_Activity")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.RadiusCall |
| SQLUser.ARACCOUNT |
| SQLUser.ARENTITY |
| SQLUser.ARRELATIONSHIP |
| dbo.RPT_client_Southwood_Call_Activity |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Call_Activity | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
