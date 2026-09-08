# sp_ins_client_usbank_firstrpc

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_client_usbank_firstrpc |

---

## Description

The stored procedure prepares a summary of customer interaction and payment activity for a set of specific clients over a rolling twelve‑month window. It begins by creating a temporary table that captures, for each customer, the earliest call date within each month, derived from the call history fact table after filtering for the designated clients, calls occurring after a fixed start date, and only those where the right‑party contact flag is set. Indexes are added to the temporary table to improve subsequent join performance.  

Next, a common table expression builds on this temporary data by left‑joining the call history fact to identify any prior calls that occurred before the earliest call in the month, and left‑joining the payment fact to capture payments made on the same day or the day after that earliest call. The expression aggregates the payment amounts and records the most recent prior call date for each customer‑month combination.  

Finally, the procedure inserts aggregated results into a target analytics table. For each month it counts the distinct customers with calls, the distinct customers whose earliest call in the month had no prior contact, and among those, the distinct customers who also made a payment on or shortly after that first call. The target table is truncated before the insert to ensure the refreshed dataset replaces any prior contents. Permissions are then granted to several users or groups to view, execute, and alter the procedure.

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
    PROC["sp_ins_client_usbank_firstrpc"]
    SRC1[("dw_mstr_dm.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("dw_mstr_dm.dbo.PAYMENT_FACT")] --> PROC
    SRC3[("dw_mstr_dm.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.client_usbank_firstrpc")]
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
| CLIENT_ANALYTICS.dbo.client_usbank_firstrpc | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
