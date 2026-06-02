# pInitWFActivity

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pInitWFActivity |

---

## Description

The procedure initiates or advances a workflow activity for a given session. First, it checks whether an unprocessed activity already exists for the session; if so, it returns that activity’s details together with the definition of the next activity in the workflow. If no activity name is supplied, it determines the most recent activity recorded for the session and uses its name as the starting point.

When there is no workflow state record for the session, the procedure inserts the first active workflow activity (the one with sort order = 1) and returns its information, marking it as unprocessed.

If a workflow state does exist, the procedure verifies whether the supplied activity name is already present for that session. If the activity is missing, it inserts a new record for that activity and returns the newly created row, again indicating it is unprocessed.

When the activity already exists, the procedure distinguishes between processed and unprocessed states. If the activity is still unprocessed, it returns the current activity’s details along with the next activity’s definition. If the activity has been processed, it calculates the next active activity in the sequence (by incrementing the sort order) and inserts a new workflow activity record for that next step, then returns the newly inserted row with an unprocessed flag.

Overall, the routine ensures that a workflow progresses session‑by‑session, creating missing steps, skipping already‑processed steps, and always supplying the caller with the current activity identifier, its name, processing status, and the definition of the subsequent activity. Access to view the procedure’s definition has been granted to several domain accounts.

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
    PROC["pInitWFActivity"]
```

---

## Read Tables

_No read tables._

---

## Write Tables

_No write tables._

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
