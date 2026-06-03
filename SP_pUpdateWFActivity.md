# pUpdateWFActivity

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pUpdateWFActivity |

---

## Description

The stored procedure updates a specific workflow activity record. It receives identifiers for the session and the activity, together with optional details such as an error message, a processed flag, and a completion timestamp. Using these inputs, it modifies the corresponding row in the Workflow_Activity table, storing the error indication, marking whether the activity has been processed, and recording the time the activity ended.

If the processed flag is set to indicate completion, the procedure then evaluates whether this activity is the final active step in the workflow for the given session. It does this by checking for the existence of a subsequent active activity; if none is found, it marks the associated workflow state as processed. Depending on whether the workflow state row was actually updated, the procedure returns a result set that includes the session identifier and a flag showing whether the workflow was closed (1) or not (0). When the processed flag is not set, the procedure simply returns the session identifier with a flag of zero, indicating that no workflow closure attempt was made.

Finally, the script grants view definition permission on the procedure to several domain accounts, allowing those users to see the procedure’s metadata.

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
