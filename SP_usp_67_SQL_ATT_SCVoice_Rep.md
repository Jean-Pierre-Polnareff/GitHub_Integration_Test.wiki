# usp_67_SQL_ATT_SCVoice_Rep

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_67_SQL_ATT_SCVoice_Rep |

---

## Description

The stored procedure begins by determining the most recent completed month to drive the reporting period. It then isolates the set of client identifiers associated with the AT&T stream by referencing client parent and dimension tables. Using these identifiers, the procedure pulls all outbound call records for the target month that meet specific disposition and sampling criteria, joining them with a lookup table to categorize call outcomes.

Next, the procedure extracts event‑level data from the call‑event API, isolating occurrences of a “second voice” indicator and a payment‑verification script, while also gathering a broad list of consumer‑related categories. It creates temporary tables to retain the earliest timestamps for each of these event types per call, and computes an opening‑time marker based on specific creditor‑name events occurring early in the call.

The procedure then enriches the call records with flags indicating whether a second voice was detected, whether payment verification occurred, and the timing of those events. It also captures the first consumer‑language utterance attributed to either the agent or the supervisor, maps those utterances to categorical groups, and derives additional metrics such as active talk time, supervisor time, agent time, and flags for promise‑to‑pay, behavior change, and second‑voice presence.

Finally, the procedure clears any existing report entries for the same month, inserts the newly calculated dataset into a reporting table, and sends a summary email detailing the row count and execution date. This end‑to‑end flow produces a consolidated view of AT&T second‑voice activity and related call characteristics for analytical consumption.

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
    SRC5[("dbo.CM_CXCATGRP")] --> PROC
    SRC6[("dbo.CM_ClientParent")] --> PROC
    SRC7[("dbo.CM_EVNTSAPI")] --> PROC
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
