# demo_sp.

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | demo_sp. |

---

## Description

The procedure begins by determining a date range: it calculates a start date three days prior to the current day and then derives the end of that month. Using this range, it pulls call records from a source table for the specified month and stores them in a temporary table. Next, it retrieves CallMiner export data for agents who had connected calls within the same period and stores distinct call identifiers. It then gathers various event records linked to those calls, including compliance hits such as MRD, Mini Miranda, creditor name, and balance, keeping only the earliest occurrence per call. Additional temporary tables are built to capture second‑voice events, consumer‑related categories, AM efforts, negotiation segments, verification points, and dissatisfaction flags. These tables are joined together to produce a comprehensive set of flags, timestamps, and counts for each call, including calculations for early hang‑up, opportunity indicators, negotiation times, and dissatisfaction scores. The final consolidated dataset is inserted into a reporting table after removing any existing rows for the same month. Finally, the procedure counts the inserted rows, formats a brief email message with the date and record count, and sends the notification to designated recipients. This workflow automates the extraction, transformation, and loading of USAA call analytics data for monthly reporting.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @Start_Date | DATETIME |
| @End_Date | DATETIME |
| @tab | CHAR(1) |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["demo_sp."]
    SRC1[("CLIENT_ANALYTICS.dbo.CM_NGIUSAARC")] --> PROC
    SRC2[("Speech_ANALYTICS.dbo.CM_CALLEXPORT")] --> PROC
    SRC3[("Speech_ANALYTICS.dbo.CM_EVNTSAPI")] --> PROC
    SRC4[("Speech_ANALYTICS.dbo.CM_EVNTSAPICMP")] --> PROC
    SRC5[("Speech_Analytics.dbo.CM_CXCATGRP")] --> PROC
    SRC6[("Speech_Analytics.dbo.CM_LVCDE")] --> PROC
    PROC --> TGT1[("Speech_Analytics.dbo.CM_Rpt_USAACMP")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.CM_NGIUSAARC |
| Speech_ANALYTICS.dbo.CM_CALLEXPORT |
| Speech_ANALYTICS.dbo.CM_EVNTSAPI |
| Speech_ANALYTICS.dbo.CM_EVNTSAPICMP |
| Speech_Analytics.dbo.CM_CXCATGRP |
| Speech_Analytics.dbo.CM_LVCDE |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| Speech_Analytics.dbo.CM_Rpt_USAACMP | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
