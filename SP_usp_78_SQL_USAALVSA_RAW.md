# usp_78_SQL_USAALVSA_RAW

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_78_SQL_USAALVSA_RAW |

---

## Description

The procedure begins by determining a date window: it sets a start date three days prior to the current day and derives the end of that month as the processing period. It then extracts call records from a Livevox source for that window and stages them in a temporary table. Separately, it pulls CallMiner export data, filtering to only those sessions that have a valid agent identifier from the Livevox data, and stages the call identifiers and related metadata. 

From the CallMiner event tables, the procedure isolates specific compliance and behavioral hits—such as MRD, Mini Miranda, creditor name, balance, second voice, consumer sentiment categories, AM efforts, negotiation events, verification events, and dissatisfaction markers—using row‑numbering to retain the earliest occurrence per call. These hit tables are joined together to build a consolidated view that flags each compliance element, captures associated timestamps, and computes derived values like the earliest consumer‑language time and various opportunity indicators (e.g., early hang‑up, verification opportunity, negotiation timing). 

Additional calculations produce dissatisfaction scores based on severity classifications, count open‑ and closed‑question occurrences, and aggregate timing metrics such as total negotiation time and time to engage. The final result set combines the Livevox call core data with all derived flags, timestamps, scores, and opportunity fields, then inserts the rows into a reporting table for the target month. After the load, the procedure logs the number of rows inserted, composes an email summary with the date and record count, and dispatches the notification via Database Mail when data was processed. Overall, the routine automates the monthly extraction, enrichment, and reporting of USAA call analytics for compliance and performance monitoring.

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
    PROC["usp_78_SQL_USAALVSA_RAW"]
    SRC1[("CLIENT_ANALYTICS.dbo.CM_NGIUSAARC")] --> PROC
    SRC2[("DBO.#Results_2_1")] --> PROC
    SRC3[("DBO.#Results_2_2")] --> PROC
    SRC4[("DBO.#Results_2_3")] --> PROC
    SRC5[("DBO.#Results_2_4")] --> PROC
    SRC6[("Speech_ANALYTICS.dbo.CM_CALLEXPORT")] --> PROC
    SRC7[("Speech_ANALYTICS.dbo.CM_EVNTSAPI")] --> PROC
    SRC8[("Speech_ANALYTICS.dbo.CM_EVNTSAPICMP")] --> PROC
    SRC9[("Speech_Analytics.dbo.CM_CXCATGRP")] --> PROC
    SRC10[("Speech_Analytics.dbo.CM_LVCDE")] --> PROC
    SRC11[("dbo.#Results")] --> PROC
    SRC12[("dbo.#Results_1")] --> PROC
    SRC13[("dbo.#Results_2")] --> PROC
    SRC14[("dbo.#Results_2_10")] --> PROC
    SRC15[("dbo.#Results_2_11")] --> PROC
    SRC16[("dbo.#Results_2_12")] --> PROC
    SRC17[("dbo.#Results_2_13")] --> PROC
    SRC18[("dbo.#Results_2_14")] --> PROC
    SRC19[("dbo.#Results_2_15")] --> PROC
    SRC20[("dbo.#Results_2_16")] --> PROC
    SRC21[("dbo.#Results_2_17")] --> PROC
    SRC22[("dbo.#Results_2_17_1")] --> PROC
    SRC23[("dbo.#Results_2_18")] --> PROC
    SRC24[("dbo.#Results_2_19")] --> PROC
    SRC25[("dbo.#Results_2_20")] --> PROC
    SRC26[("dbo.#Results_2_5")] --> PROC
    SRC27[("dbo.#Results_2_6")] --> PROC
    SRC28[("dbo.#Results_2_7")] --> PROC
    SRC29[("dbo.#Results_2_8")] --> PROC
    SRC30[("dbo.#Results_2_9")] --> PROC
    SRC31[("dbo.#Results_2_9_1")] --> PROC
    PROC --> TGT1[("Speech_Analytics.dbo.CM_Rpt_USAACMP")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.CM_NGIUSAARC |
| DBO.#Results_2_1 |
| DBO.#Results_2_2 |
| DBO.#Results_2_3 |
| DBO.#Results_2_4 |
| Speech_ANALYTICS.dbo.CM_CALLEXPORT |
| Speech_ANALYTICS.dbo.CM_EVNTSAPI |
| Speech_ANALYTICS.dbo.CM_EVNTSAPICMP |
| Speech_Analytics.dbo.CM_CXCATGRP |
| Speech_Analytics.dbo.CM_LVCDE |
| dbo.#Results |
| dbo.#Results_1 |
| dbo.#Results_2 |
| dbo.#Results_2_10 |
| dbo.#Results_2_11 |
| dbo.#Results_2_12 |
| dbo.#Results_2_13 |
| dbo.#Results_2_14 |
| dbo.#Results_2_15 |
| dbo.#Results_2_16 |
| dbo.#Results_2_17 |
| dbo.#Results_2_17_1 |
| dbo.#Results_2_18 |
| dbo.#Results_2_19 |
| dbo.#Results_2_20 |
| dbo.#Results_2_5 |
| dbo.#Results_2_6 |
| dbo.#Results_2_7 |
| dbo.#Results_2_8 |
| dbo.#Results_2_9 |
| dbo.#Results_2_9_1 |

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
