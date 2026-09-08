# sp_ins_Web_Waterfall_Visits_by_Source

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_Web_Waterfall_Visits_by_Source |

---

## Description

The script begins by switching the database context to the CLIENT_ANALYTICS database using the USE statement, ensuring that all subsequent objects are created or referenced within that specific database. Following the context change, two session‑level settings are explicitly configured. First, ANSI_NULLS is turned ON, which dictates how the server evaluates equality and inequality comparisons against NULL values; when this option is enabled, any comparison with NULL yields UNKNOWN rather than TRUE or FALSE, aligning with the SQL‑92 standard. Second, QUOTED_IDENTIFIER is also set ON, allowing identifiers such as table names, column names, or aliases to be delimited by double quotation marks and enabling literal strings to be enclosed in single quotes without ambiguity. These settings are persisted for the duration of the session and influence the behavior of the stored procedure that is defined later in the script. By establishing these options before the procedure definition, the script guarantees that the procedure will be compiled and executed under a consistent set of SQL Server semantics, reducing the risk of unexpected results due to differing connection settings. The GO statements batch the commands, ensuring each setting is applied before moving on to the next section of the script. Overall, this preparatory block configures the environment for the stored procedure that follows, promoting reliable and standards‑compliant execution.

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
    PROC["sp_ins_Web_Waterfall_Visits_by_Source"]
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
