# usp_79_SQL_PAYINFO_RAW_AXP

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_79_SQL_PAYINFO_RAW_AXP |

---

## Description

The procedure begins by establishing a date window based on the current date: it determines a start date three days prior, derives a calendar start date as the first day of the preceding month, and sets an end date as the last day of that month. Using these dates, it pulls call‑event records from two speech‑analytics tables for specific categories related to payment information and verifier language, normalizing timestamps and storing the result in a temporary table.

Next, it gathers call‑detail records for a particular recorder, excluding certain agent roles and restricting to calls occurring on or after a fixed date, while ensuring the call IDs match those identified in the payment‑information event set. It also retrieves client identifiers from an external source and joins them to the call details to flag valid clients.

The workflow then creates several temporary tables to isolate unique occurrences of each event type (payment‑information, SBB payment info, verifier language) by ranking timestamps per call. It calculates time differences between related events and builds flags indicating whether a verifier language event occurred within a specified window after a payment‑information event.

Subsequently, it merges the cleaned call details with account‑status data, derives additional indicator fields (such as pending status, possible inference, and agent‑specific flags), and inserts the final enriched dataset into a reporting table. Finally, it counts the inserted rows, formats an email summary with the count and date, and sends the notification if any rows were processed. The overall purpose is to populate a daily report of legal‑agent payment‑information calls, enriching them with timing relationships and status indicators for downstream analysis.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @Start_Date | DATETIME |
| @ClStart_Date | DATETIME |
| @End_Date | DATETIME |
| @tab | CHAR(1) |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_79_SQL_PAYINFO_RAW_AXP"]
    SRC1[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.custom_amex_export")] --> PROC
    SRC2[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.master")] --> PROC
    SRC3[("Speech_Analytics.dbo.CM_CALLEXPORT")] --> PROC
    SRC4[("Speech_Analytics.dbo.CM_Dim_AXPLEGAL_AGENT")] --> PROC
    SRC5[("Speech_Analytics.dbo.CM_EVNTSAPI")] --> PROC
    SRC6[("Speech_Analytics.dbo.CM_EVNTSAPICMP")] --> PROC
    SRC7[("dbo.#ACCLIST")] --> PROC
    SRC8[("dbo.#AccPND")] --> PROC
    SRC9[("dbo.#RPCCalls")] --> PROC
    SRC10[("dbo.#RPCCalls1")] --> PROC
    SRC11[("dbo.#RPCCalls2")] --> PROC
    SRC12[("dbo.#RPCCalls3")] --> PROC
    SRC13[("dbo.#RPCCallsFnl")] --> PROC
    SRC14[("dbo.#RPCCalls_1")] --> PROC
    SRC15[("dbo.#RPCCalls_1_1")] --> PROC
    SRC16[("dbo.#RPCCalls_2")] --> PROC
    SRC17[("dbo.#RPCCalls_2_1")] --> PROC
    SRC18[("dbo.#RPCCalls_2_2")] --> PROC
    SRC19[("dbo.#RPCCalls_2_3")] --> PROC
    SRC20[("dbo.#RPCCalls_3")] --> PROC
    SRC21[("dbo.#RPCCalls_4")] --> PROC
    SRC22[("dbo.#RPCCalls_5")] --> PROC
    SRC23[("dbo.#RPCCalls_6")] --> PROC
    SRC24[("dbo.#RPCCalls_7")] --> PROC
    SRC25[("dbo.#Results")] --> PROC
    PROC --> TGT1[("Speech_Analytics.dbo.CM_Rpt_AXPLegalPayInfo")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.custom_amex_export |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.master |
| Speech_Analytics.dbo.CM_CALLEXPORT |
| Speech_Analytics.dbo.CM_Dim_AXPLEGAL_AGENT |
| Speech_Analytics.dbo.CM_EVNTSAPI |
| Speech_Analytics.dbo.CM_EVNTSAPICMP |
| dbo.#ACCLIST |
| dbo.#AccPND |
| dbo.#RPCCalls |
| dbo.#RPCCalls1 |
| dbo.#RPCCalls2 |
| dbo.#RPCCalls3 |
| dbo.#RPCCallsFnl |
| dbo.#RPCCalls_1 |
| dbo.#RPCCalls_1_1 |
| dbo.#RPCCalls_2 |
| dbo.#RPCCalls_2_1 |
| dbo.#RPCCalls_2_2 |
| dbo.#RPCCalls_2_3 |
| dbo.#RPCCalls_3 |
| dbo.#RPCCalls_4 |
| dbo.#RPCCalls_5 |
| dbo.#RPCCalls_6 |
| dbo.#RPCCalls_7 |
| dbo.#Results |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| Speech_Analytics.dbo.CM_Rpt_AXPLegalPayInfo | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
