# sp_insert_RPT_SMS_Optout_detail_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_SMS_Optout_detail_1 |

---

## Description

The stored procedure builds a temporary set of records representing SMS opt‑out events that occurred within the last 31 days. It pulls data from a source staging set, filtering for rows where the livevox result indicates a stop request, while excluding specific customer‑source combinations that are known to be test or irrelevant data. After this filtering, the procedure inserts the qualifying records into a reporting table that tracks SMS opt‑out details. Before insertion, it checks the target table to ensure that each session identifier is not already present, thereby preventing duplicate entries. The insert operation also populates a call date derived from the call start timestamp and records the current date and time as the insert date. The procedure is designed to be called exclusively by another stored procedure that manages the overall SMS opt‑out exception handling process, and it is not intended to be executed stand‑alone. Overall, the routine captures new opt‑out occurrences, cleanses them according to business rules, and appends them to a historical opt‑out log for downstream reporting and analytics.

---

## Parameters

_No parameters._

---

## Declared Variables

_No declared variables._

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_RPT_SMS_Optout_detail_1"]
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_detail")]
```

---

## Read Tables

_No read tables._

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_SMS_Optout_detail | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
