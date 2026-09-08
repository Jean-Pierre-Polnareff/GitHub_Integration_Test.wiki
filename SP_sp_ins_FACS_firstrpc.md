# sp_ins_FACS_firstrpc

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_FACS_firstrpc |

---

## Description

The stored procedure prepares a summary of first‑time right‑party contacts and associated payments for each client stream over the preceding twelve months. It begins by extracting, from the call‑history fact, the earliest call date for every customer within each calendar month, excluding calls marked as belonging to a test client. This intermediate result set is stored in a temporary table and indexed on customer identifier and the earliest call date to improve subsequent look‑ups.

Next, a common table expression joins the temporary set back to the call‑history fact to locate any prior right‑party contacts for the same customer that occurred before the identified first call of the month, and also joins to the payment fact to capture any payment applied on the same day or the day after that first call. The expression aggregates, for each customer‑month combination, the most recent prior call date and the total payment amount applied.

Finally, the procedure truncates the target reporting table and inserts aggregated counts derived from the expression: the total distinct customers with a right‑party contact in the month, the count of those contacts that had no prior contact (i.e., first‑time contacts), and the count of first‑time contacts that also had a payment applied. The insertion groups the results by month, client identifier, employee identifier, client parent, and client stream, providing a concise view of first‑contact activity and its payment conversion for reporting purposes.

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
    PROC["sp_ins_FACS_firstrpc"]
    SRC1[("dw_mstr_dm.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("dw_mstr_dm.dbo.PAYMENT_FACT")] --> PROC
    SRC3[("dw_mstr_dm.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_FACS_firstrpc")]
```

---

## Read Tables

| Table |
|-------|
| dw_mstr_dm.dbo.CALL_HISTORY_FACT |
| dw_mstr_dm.dbo.PAYMENT_FACT |
| dw_mstr_dm.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_FACS_firstrpc | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
