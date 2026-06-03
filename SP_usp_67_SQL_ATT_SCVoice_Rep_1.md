# usp_67_SQL_ATT_SCVoice_Rep_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_67_SQL_ATT_SCVoice_Rep_1 |

---

## Description

This stored procedure generates a detailed report for AT&T second voice analysis by processing call event data. It begins by determining the end-of-month date for automatic execution, typically set to the previous month's end date. The procedure then identifies AT&T-related client information by filtering client parent records and mapping them to client IDs from dimension and stream tables.

The core processing involves retrieving call records for the specified month from the call export table, filtering for outbound calls with specific disposition categories (RPC or PTP) and excluding sample calls. It then enriches these call records with various event data from the events API table, including:
- Second voice events ("EN Second Voice")
- Payment verification events ("EN_Supervisor Payment Script")
- Multiple consumer interaction categories (like debt validation, disputes, promises, etc.)
- Opening events related to creditor names and balances

Using temporary tables, the procedure isolates the most recent occurrences of specific events per call (such as the latest second voice event or payment verification event). It calculates timing metrics by comparing event timestamps with call start times to determine:
- Whether second voice or payment verification occurred
- The exact timing of these events within the call
- Agent and supervisor talk time segmentation
- Actual talk time excluding silence
- Language categorization for consumer interactions (separating agent and supervisor utterances)

The procedure further categorizes consumer language events into predefined groups using a category mapping table. It calculates behavioral change flags by comparing agent and supervisor language category groups. Finally, it aggregates all metrics into a final result set, clears existing data for the target month in the reporting table, inserts the new results, and sends an execution notification email with the row count processed. The report provides comprehensive insights into call handling, compliance verification, and customer interaction patterns for AT&T campaigns.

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
    PROC["usp_67_SQL_ATT_SCVoice_Rep_1"]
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
