# usp_68_SQL_AXPLEGAL_LTO

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_68_SQL_AXPLEGAL_LTO |

---

## Description

The procedure begins by determining the end‑of‑month date for the automated execution, using the current system date adjusted to the previous day and then applying the EOMONTH function. It then extracts a distinct set of call records for that month from the core call export table, filtering to only those calls associated with a specific legal category and excluding sample records.  

Subsequent steps create a series of temporary tables to isolate various behavioral markers found in the event stream, such as instances of Legal Talk Off, Second Voice, Down Payment language, negotiation periods, and a range of consumer‑related utterances. For each marker the procedure captures the earliest or latest occurrence time, flags whether the marker appears, and, where relevant, computes relative timing before or after other markers.  

These isolated markers are then combined into a comprehensive result set that includes call‑level details, timestamps for opening, negotiation, and each behavioral event, along with categorical groupings derived from reference tables. The final data set is cleaned, enriched with week‑of‑month and call‑duration buckets, and inserted into a reporting table in the Speech Analytics schema.  

After the data load, the procedure counts the rows inserted, formats a brief summary message, and sends an email notification to designated recipients when new records have been processed. This end‑to‑end flow provides a structured, monthly snapshot of legal‑talk‑off occurrences and associated consumer behaviors for downstream analysis.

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
    PROC["usp_68_SQL_AXPLEGAL_LTO"]
    SRC1[("DBO.CM_CALLEXPORT")] --> PROC
    SRC2[("DBO.CM_LVCDE")] --> PROC
    SRC3[("Speech_Analytics.dbo.CM_DIMAXPRcodes")] --> PROC
    SRC4[("dbo.#Results")] --> PROC
    SRC5[("dbo.#Results1")] --> PROC
    SRC6[("dbo.#Results2")] --> PROC
    SRC7[("dbo.#Results3")] --> PROC
    SRC8[("dbo.#Results4")] --> PROC
    SRC9[("dbo.#Results5")] --> PROC
    SRC10[("dbo.#Results7")] --> PROC
    SRC11[("dbo.#Results8")] --> PROC
    SRC12[("dbo.#Results8_1")] --> PROC
    SRC13[("dbo.#Results8_2")] --> PROC
    SRC14[("dbo.#Results9")] --> PROC
    SRC15[("dbo.#Results_1")] --> PROC
    SRC16[("dbo.#Results_2")] --> PROC
    SRC17[("dbo.#Results_3")] --> PROC
    SRC18[("dbo.#Results_3_1")] --> PROC
    SRC19[("dbo.#Results_3_2")] --> PROC
    SRC20[("dbo.#Results_4")] --> PROC
    SRC21[("dbo.#Results_5")] --> PROC
    SRC22[("dbo.#Results_5_1")] --> PROC
    SRC23[("dbo.#Results_5_2")] --> PROC
    SRC24[("dbo.#Results_6")] --> PROC
    SRC25[("dbo.#Results_6_1")] --> PROC
    SRC26[("dbo.#Results_6_2")] --> PROC
    SRC27[("dbo.#Results_7")] --> PROC
    SRC28[("dbo.#Results_7_1")] --> PROC
    SRC29[("dbo.#Results_7_2")] --> PROC
    SRC30[("dbo.CM_CXCATGRP")] --> PROC
    SRC31[("dbo.CM_EVNTSAPI")] --> PROC
    PROC --> TGT1[("Speech_Analytics.dbo.CM_Rpt_AXPLegalTO")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DBO.CM_CALLEXPORT |
| DBO.CM_LVCDE |
| Speech_Analytics.dbo.CM_DIMAXPRcodes |
| dbo.#Results |
| dbo.#Results1 |
| dbo.#Results2 |
| dbo.#Results3 |
| dbo.#Results4 |
| dbo.#Results5 |
| dbo.#Results7 |
| dbo.#Results8 |
| dbo.#Results8_1 |
| dbo.#Results8_2 |
| dbo.#Results9 |
| dbo.#Results_1 |
| dbo.#Results_2 |
| dbo.#Results_3 |
| dbo.#Results_3_1 |
| dbo.#Results_3_2 |
| dbo.#Results_4 |
| dbo.#Results_5 |
| dbo.#Results_5_1 |
| dbo.#Results_5_2 |
| dbo.#Results_6 |
| dbo.#Results_6_1 |
| dbo.#Results_6_2 |
| dbo.#Results_7 |
| dbo.#Results_7_1 |
| dbo.#Results_7_2 |
| dbo.CM_CXCATGRP |
| dbo.CM_EVNTSAPI |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| Speech_Analytics.dbo.CM_Rpt_AXPLegalTO | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
