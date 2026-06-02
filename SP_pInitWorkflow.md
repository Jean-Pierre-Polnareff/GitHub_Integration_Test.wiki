# pInitWorkflow

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pInitWorkflow |

---

## Description

The stored procedure begins by ensuring that row counts are not returned to the client. It then evaluates whether there are any workflow state records that have not been processed and whose associated activity records are also unprocessed. If such records exist, the procedure simply returns the session identifier, activity identifier, and activity name for those unprocessed state‑activity pairs.  

When no unprocessed state‑activity pairs are found, the procedure attempts to identify the next activity to be executed for the oldest unprocessed workflow state. It determines the earliest create date among unprocessed states, locates the state(s) with that date, finds the activity linked to each state, and looks up the corresponding definition in the Workflow_Activities table to obtain the sort order. If a subsequent activity (with a sort value one greater than the current activity’s sort) exists and is active, the procedure returns the session identifier together with the identifier and name of that next activity.  

If there is no subsequent active activity, the procedure marks the oldest unprocessed workflow state as processed by updating its IsProcessed flag. Finally, it inserts a new row into the Workflow_State table, capturing the session identifier and default timestamps, and returns the newly created session identifier along with placeholder values for activity identifier and name. Throughout, the procedure controls workflow progression by checking, updating, and inserting state and activity information as needed.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @t | TABLE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["pInitWorkflow"]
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
