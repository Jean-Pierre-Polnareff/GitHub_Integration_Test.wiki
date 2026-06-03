# usp_67_SQL_ATT_SCVoice_Rep

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_67_SQL_ATT_SCVoice_Rep |

---

## Description

The stored procedure `usp_67_SQL_ATT_SCVoice_Rep` generates a daily report for AT&T second voice analysis by processing call and event data. It begins by determining the end-of-month date for the previous month (three days prior to today) to focus on relevant data. It identifies AT&T-related clients through temporary tables by filtering client names and streams. Call data for the specified month is retrieved, filtering for outbound calls with specific disposition categories ('RPC' or 'PTP') and AT&T client identifiers. 

The procedure then extracts specific event types from the events API: second voice events ('EN Second Voice'), payment verification events ('EN_Supervisor Payment Script'), and a predefined list of additional categories (e.g., 'EN COVID19', 'EN Income Pitch'). For each event type, it isolates the most recent occurrence per call using row numbering. Opening events ('EN AXP Creditor Name', 'EN AXP Balance') within the first 180 seconds of a call are identified to establish call timing. 

Language events are processed to distinguish agent and supervisor interactions, capturing the earliest occurrence of each. These events are mapped to category groups via a lookup table. The core call data is combined with derived metrics: actual talk time, supervisor and agent time segments, flags for payment verification and second voice occurrence, and behavior change indicators based on language category alignment. 

Finally, the procedure updates a target report table (`Speech_Analytics.dbo.CM_Rpt_ATTSVDC`) by clearing prior month's data and inserting the newly computed results. It concludes by emailing a summary of the row count processed to designated stakeholders, confirming execution. The overall purpose is to analyze agent-supervisor interactions, language usage, and call outcomes for AT&T campaigns within a monthly window.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @End_Month | DATETIME |
| @tab | CHAR(1) |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_67_SQL_ATT_SCVoice_Rep"]
    SRC1[("DBO.CM_CALLEXPORT")] --> PROC
    SRC2[("DBO.CM_LVCDE")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC5[("dbo.#Results")] --> PROC
    SRC6[("dbo.#Results1")] --> PROC
    SRC7[("dbo.#Results2")] --> PROC
    SRC8[("dbo.#ResultsM")] --> PROC
    SRC9[("dbo.#ResultsM1")] --> PROC
    SRC10[("dbo.#ResultsPV")] --> PROC
    SRC11[("dbo.#Results_1")] --> PROC
    SRC12[("dbo.#Results_2")] --> PROC
    SRC13[("dbo.#Results_3")] --> PROC
    SRC14[("dbo.#Results_4")] --> PROC
    SRC15[("dbo.#Results_5")] --> PROC
    SRC16[("dbo.#Results_5_1")] --> PROC
    SRC17[("dbo.#Results_5_2")] --> PROC
    SRC18[("dbo.#Results_6")] --> PROC
    SRC19[("dbo.#Results_7")] --> PROC
    SRC20[("dbo.#Results_8")] --> PROC
    SRC21[("dbo.CM_CXCATGRP")] --> PROC
    SRC22[("dbo.CM_ClientParent")] --> PROC
    SRC23[("dbo.CM_EVNTSAPI")] --> PROC
    PROC --> TGT1[("Speech_Analytics.dbo.CM_Rpt_ATTSVDC")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DBO.CM_CALLEXPORT |
| DBO.CM_LVCDE |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.TblClientStreams |
| dbo.#Results |
| dbo.#Results1 |
| dbo.#Results2 |
| dbo.#ResultsM |
| dbo.#ResultsM1 |
| dbo.#ResultsPV |
| dbo.#Results_1 |
| dbo.#Results_2 |
| dbo.#Results_3 |
| dbo.#Results_4 |
| dbo.#Results_5 |
| dbo.#Results_5_1 |
| dbo.#Results_5_2 |
| dbo.#Results_6 |
| dbo.#Results_7 |
| dbo.#Results_8 |
| dbo.CM_CXCATGRP |
| dbo.CM_ClientParent |
| dbo.CM_EVNTSAPI |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| Speech_Analytics.dbo.CM_Rpt_ATTSVDC | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
