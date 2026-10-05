# sp_ins_RPT_DialerExceptionClientSpecific

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_RPT_DialerExceptionClientSpecific |

---

## Description

The stored procedure refreshes a daily dialer‑exception report for a defined recent period. It first determines a cutoff date based on the current date and removes any existing report rows that fall on or after that date. Then it extracts detail records from a source table that represent call activity meeting one or more exception conditions, such as limits on calls per day or week, time‑gap rules, or geographic restrictions. For each qualifying record it gathers related client‑stream information to obtain the parent hierarchy and computes a flag indicating whether any exception condition is true. These enriched rows are inserted into the target reporting table. Finally, the procedure adds a placeholder row for each distinct client‑vertical combination within the same date window, populated with empty or default values and a zero exception flag, ensuring the report always contains at least one entry per client‑vertical pair even when no exceptions are found. This approach maintains a consistent report structure while highlighting actual exception occurrences.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @Startdate | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_ins_RPT_DialerExceptionClientSpecific"]
    SRC1[("DW_MSTR_DM.dbo.DialerExceptionClientSpecific")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_DialerExceptionClientSpecific")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DialerExceptionClientSpecific |
| DW_MSTR_DM.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_DialerExceptionClientSpecific | DELETE, INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
