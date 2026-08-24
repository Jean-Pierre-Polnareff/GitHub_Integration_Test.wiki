# sp_insert_RPT_SMS_Optout_detail

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_SMS_Optout_detail |

---

## Description

This stored procedure populates a reporting table with SMS opt‑out events that occurred in the most recent 31‑day window. It begins by building a temporary collection of candidate records drawn from a source dataset that contains SMS interaction details. The collection is filtered to retain only those interactions where the live vox result indicates a stop request, while explicitly excluding a set of known test or third‑party customer identifiers that have been deemed irrelevant for opt‑out tracking.  

Once the filtered set is prepared, the procedure attempts to insert these records into the target reporting table. To avoid duplicating entries, it performs a left join against the existing reporting data using the session identifier as the matching key; only rows that do not already have a matching session identifier are passed through for insertion. For each inserted row, the procedure also records the current timestamp as the insert date, capturing when the opt‑out detail was added to the report.  

The procedure is designed to be invoked exclusively by a higher‑level process that manages SMS opt‑out handling and is not intended to be run stand‑alone. By continually adding new, unique opt‑out occurrences, it maintains an up‑to‑date log of customers who have requested to cease SMS communications, supporting downstream compliance and reporting needs.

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
    PROC["sp_insert_RPT_SMS_Optout_detail"]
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
