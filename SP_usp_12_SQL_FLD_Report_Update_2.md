# usp_12_SQL_FLD_Report_Update_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_12_SQL_FLD_Report_Update_2 |

---

## Description

This stored procedure automates the generation of a compliance‑focused first‑line‑of‑defense report. It begins by establishing a runtime date window based on either a supplied execution date or the current date, then derives month‑end and intermediate reference dates used to filter call records. The core logic extracts call export data, enriches it with disposition categories, and builds a series of temporary tables that progressively flag various compliance indicators such as right‑party contacts, promise‑to‑pay outcomes, third‑party interactions, voicemail encounters, and specific language or event hits (e.g., MRD, Mini Miranda, creditor name, balance disclosures). Subsequent steps apply business rules to convert raw hits into opportunity flags, adjust for special cases like disposition codes, skill‑based routing, and voicemail handling, and finally consolidate RPC and third‑party call sets into a unified result set. The procedure clears any prior report entries for the target month, inserts the newly computed records into a reporting table, and composes an email summary that includes a count of processed calls and a link to the detailed result set, which is then dispatched via Database Mail. Through this sequence, the routine delivers a structured, auditable snapshot of call compliance metrics for downstream analysis and reporting.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @mail_to | VARCHAR(1500) | INPUT |
| @mail_cc | VARCHAR(1500) | INPUT |
| @exec_db | VARCHAR(50) | INPUT |
| @exec_date | DATETIME | INPUT |

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @prefix_subject | AS |
| @Exe_Date | DATETIME |
| @End_Month | DATETIME |
| @Call_Month | DATETIME |
| @tab | CHAR(1) |
| @query1 | VARCHAR |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_12_SQL_FLD_Report_Update_2"]
    SRC1[("DBO.#Results1_4")] --> PROC
    SRC2[("DBO.#Results1_5")] --> PROC
    SRC3[("DBO.#Results1_6")] --> PROC
    SRC4[("DBO.#Results1_7")] --> PROC
    SRC5[("DBO.#Results_2")] --> PROC
    SRC6[("DBO.#Results_8")] --> PROC
    SRC7[("Speech_Analytics.dbo.cm_connattr")] --> PROC
    SRC8[("dbo.#Results")] --> PROC
    SRC9[("dbo.#Results1")] --> PROC
    SRC10[("dbo.#Results1_1")] --> PROC
    SRC11[("dbo.#Results1_2")] --> PROC
    SRC12[("dbo.#Results1_2_1")] --> PROC
    SRC13[("dbo.#Results1_2_2")] --> PROC
    SRC14[("dbo.#Results1_3")] --> PROC
    SRC15[("dbo.#Results_1")] --> PROC
    SRC16[("dbo.#Results_10")] --> PROC
    SRC17[("dbo.#Results_11")] --> PROC
    SRC18[("dbo.#Results_13")] --> PROC
    SRC19[("dbo.#Results_14")] --> PROC
    SRC20[("dbo.#Results_15")] --> PROC
    SRC21[("dbo.#Results_16")] --> PROC
    SRC22[("dbo.#Results_17")] --> PROC
    SRC23[("dbo.#Results_18")] --> PROC
    SRC24[("dbo.#Results_19")] --> PROC
    SRC25[("dbo.#Results_20")] --> PROC
    SRC26[("dbo.#Results_3")] --> PROC
    SRC27[("dbo.#Results_4")] --> PROC
    SRC28[("dbo.#Results_5")] --> PROC
    SRC29[("dbo.#Results_6")] --> PROC
    SRC30[("dbo.#Results_7")] --> PROC
    SRC31[("dbo.#Results_9")] --> PROC
    SRC32[("dbo.CM_CALLEXPORT")] --> PROC
    SRC33[("dbo.CM_EVNTSAPICMP")] --> PROC
    SRC34[("dbo.CM_LVCDE")] --> PROC
    PROC --> TGT1[("dbo.CM_CMPFLDREP")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DBO.#Results1_4 |
| DBO.#Results1_5 |
| DBO.#Results1_6 |
| DBO.#Results1_7 |
| DBO.#Results_2 |
| DBO.#Results_8 |
| Speech_Analytics.dbo.cm_connattr |
| dbo.#Results |
| dbo.#Results1 |
| dbo.#Results1_1 |
| dbo.#Results1_2 |
| dbo.#Results1_2_1 |
| dbo.#Results1_2_2 |
| dbo.#Results1_3 |
| dbo.#Results_1 |
| dbo.#Results_10 |
| dbo.#Results_11 |
| dbo.#Results_13 |
| dbo.#Results_14 |
| dbo.#Results_15 |
| dbo.#Results_16 |
| dbo.#Results_17 |
| dbo.#Results_18 |
| dbo.#Results_19 |
| dbo.#Results_20 |
| dbo.#Results_3 |
| dbo.#Results_4 |
| dbo.#Results_5 |
| dbo.#Results_6 |
| dbo.#Results_7 |
| dbo.#Results_9 |
| dbo.CM_CALLEXPORT |
| dbo.CM_EVNTSAPICMP |
| dbo.CM_LVCDE |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| dbo.CM_CMPFLDREP | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
