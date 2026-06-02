# pUpdateWFActivity

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pUpdateWFActivity |

---

## Description

The stored procedure updates a specific workflow activity record. It receives identifiers for a workflow session and an activity, along with optional details such as an error message, a flag indicating whether the activity has been processed, and a timestamp for when the activity ended. Using these inputs, the procedure modifies the corresponding row in the Workflow_Activity table, setting the error message, processed flag, and end time to the supplied values.

If the processed flag is set to indicate completion, the procedure then checks whether this activity is the final active step in the workflow sequence. It does this by joining the activity with its workflow definition and looking for any subsequent active activity. When no further activity exists, it marks the overall workflow state as processed. Depending on whether the workflow state row was actually updated, the procedure returns a result set that includes the session identifier and a value indicating whether the workflow was closed (1) or not (0).

When the processed flag is not set, the procedure simply returns the session identifier together with a zero, indicating that the workflow remains open. After the procedure’s logic, permissions are granted to several domain users allowing them to view the definition of the object. This enables authorized personnel to inspect the procedure while preventing them from altering it.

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
