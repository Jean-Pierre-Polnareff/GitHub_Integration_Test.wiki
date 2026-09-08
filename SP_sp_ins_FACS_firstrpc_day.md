# sp_ins_FACS_firstrpc_day

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_FACS_firstrpc_day |

---

## Description

The stored procedure begins by setting the session options to prevent row‑count messages and to treat quoted identifiers as delimiters. It then extracts a set of call‑history records, joining them with client‑stream information to exclude any test‑client streams and to limit the data to the most recent twelve months while requiring a right‑party contact flag. For each combination of call date, customer, client, employee, stream, and parent, it determines the earliest call date and stores this intermediate result in a temporary table, adding indexes on the customer identifier and the earliest call date to speed subsequent look‑ups.

After preparing the temporary table, the procedure truncates a target reporting table to remove any existing data. It then defines a common table expression that left‑joins the temporary earliest‑call set back to the full call‑history to locate any prior contacts for the same customer and to the payment fact to capture any payments made on the same day as the earliest call or the following day. The expression aggregates, for each customer, the maximum prior call date and the total payment amount applied.

Finally, the procedure inserts into the reporting table a summary that counts distinct customers with any RPC, distinct customers whose earliest RPC had no prior contact (i.e., first RPCs), and distinct customers among those first RPCs that also recorded a payment. The summary is grouped by call date, client, employee, parent client, and stream, providing a daily view of first‑right‑party contacts and their payment outcomes for analytical reporting.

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
    PROC["sp_ins_FACS_firstrpc_day"]
    SRC1[("dw_mstr_dm.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("dw_mstr_dm.dbo.PAYMENT_FACT")] --> PROC
    SRC3[("dw_mstr_dm.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_FACS_firstrpc_day")]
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
| CLIENT_ANALYTICS.dbo.RPT_FACS_firstrpc_day | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
