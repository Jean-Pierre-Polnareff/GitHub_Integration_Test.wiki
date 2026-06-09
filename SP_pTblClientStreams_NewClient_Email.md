# pTblClientStreams_NewClient_Email

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pTblClientStreams_NewClient_Email |

---

## Description

The stored procedure identifies client identifiers that are present in the LU_Customer table but absent from the TblClientStreams table, indicating new clients that have not yet been recorded in the streams table. It creates a temporary global table to hold these identifiers along with a count of associated customer accounts. If any such identifiers are found, the procedure inserts them into TblClientStreams with the current date as the insert timestamp and then sends an email notification containing the list of newly added client IDs. If no new identifiers are detected, the procedure instead extracts client IDs from TblClientStreams where the parent reference is null, places them into another temporary global table, and, when this set is not empty, emails the same list of client IDs. Throughout the execution, the procedure suppresses row‑count messages, uses locking hints to minimize contention on source tables, and relies on database mail to deliver the results to designated recipients, marking the messages as high importance. This logic ensures that stakeholders are informed whenever fresh client data is either added to the streams table or when existing top‑level client records are present for review.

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
    PROC["pTblClientStreams_NewClient_Email"]
    SRC1[("DW_MSTR_DM.dbo.LU_Customer")] --> PROC
    PROC --> TGT1[("DW_MSTR_DM.dbo.TblClientStreams")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.LU_Customer |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| DW_MSTR_DM.dbo.TblClientStreams | INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
