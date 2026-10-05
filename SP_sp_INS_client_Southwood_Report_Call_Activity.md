# sp_INS_client_Southwood_Report_Call_Activity

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_client_Southwood_Report_Call_Activity |

---

## Description

The script begins by switching the session to the CLIENT_ANALYTICS database using the USE statement, ensuring that any subsequent objects are created or referenced within that database context. It then enables ANSI_NULLS, which enforces ISO‑standard behavior for comparisons involving NULL values, making equality and inequality checks evaluate to UNKNOWN instead of TRUE or FALSE when a NULL is involved. Following that, QUOTED_IDENTIFIER is turned on, allowing delimited identifiers (such as table or column names) to be enclosed in double quotation marks and causing literal strings to be interpreted only when wrapped in single quotes. These settings are applied at the session level to guarantee consistent handling of NULLs and identifier parsing for the stored procedure that follows. Although the actual definition of the stored procedure [dbo].[sp_INS_client_Southwood_Report_Call_Activity] is not visible in the excerpt, the preceding commands prepare the environment so that the procedure, once created, will execute with the specified NULL semantics and identifier rules, promoting predictable and standards‑compliant behavior across the database. The GO batches separate the commands, allowing each setting to take effect before the procedure is defined.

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
    PROC["sp_INS_client_Southwood_Report_Call_Activity"]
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
