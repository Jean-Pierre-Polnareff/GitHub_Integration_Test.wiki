# pUpdateWFActivity

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pUpdateWFActivity |

---

## Description

The stored procedure updates a specific workflow activity record identified by a session identifier and an activity identifier. It supplies optional information such as an error message, a processed flag, and an end time, which are written to the activity row. After the update, the procedure checks the processed flag. If the flag indicates that the activity has been processed, the procedure attempts to determine whether this activity is the final step in its workflow. It does this by examining the activity’s definition in the workflow definition table, looking for any subsequent active activity that follows it in sort order. If no subsequent activity is found, the procedure marks the associated workflow state as processed and returns a result set indicating that the workflow has been completed; otherwise, it returns a result set indicating that the workflow remains incomplete. If the processed flag is not set, the procedure simply returns a result set indicating that the workflow is not processed. Regardless of the outcome, the procedure always returns the session identifier together with a binary value reflecting the workflow’s completion status. Finally, permissions to view the procedure’s definition are granted to several domain users.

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
    PROC["pUpdateWFActivity"]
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
