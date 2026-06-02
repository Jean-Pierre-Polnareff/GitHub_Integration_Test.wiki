# pGetWFState

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pGetWFState |

---

## Description

The stored procedure begins by cleaning up any workflow activity records that have an empty activity name and have not yet been processed. It then prepares a temporary holding area for workflow state information.  

Next, it populates that temporary table with a set of rows obtained by joining the workflow state table to the workflow activity table and to a reference table of active activities. The join is performed only on records where both the state and the activity are marked as unprocessed. For each matching row it captures the session identifier, the most recent activity identifier, the activity name, its processed flag, a sort order value, the name of the subsequent activity, and the timestamp of the last update. The rows are ordered by the update time in descending order before being stored.

After the temporary table is filled, the procedure checks whether it contains any data. If rows are present, it returns those rows sorted by update time in ascending order, providing a chronological view of the current workflow activities.  

If the temporary table ends up empty, the procedure falls back to a alternative query. It determines the highest session identifier and the highest activity identifier among all unprocessed state‑activity pairs, then retrieves the corresponding activity details. Using the sort order from the active activities reference, it locates the next activity in the sequence (the activity whose sort value is one greater than the current activity’s sort) and returns that single record, which includes the session, activity, its name, processed flag, sort order, and the name of the following activity.  

Overall, the routine cleans stale activity entries, assembles a snapshot of the current workflow state, and either returns a list of active workflow steps ordered by time or, when no active steps are found, provides the most recent activity and its immediate successor. This supplies callers with a concise view of where a workflow currently stands and what step should follow.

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
    PROC["pGetWFState"]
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
