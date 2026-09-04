# sp_insert_fact_dial_excpt_call_attempts 

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_call_attempts  |

---

## Description

The script begins by switching the session to the CLIENT_ANALYTICS database, ensuring that all subsequent statements are executed within that context. It then turns on ANSI_NULLS and QUOTED_IDENTIFIER options, which enforce standard‑compliant behavior for handling null values and allow identifiers to be delimited with double quotation marks. After establishing these settings, the code defines a stored procedure named sp_insert_fact_dial_excpt_call_attempts. The purpose of this procedure is to insert records into a fact table that captures call attempt events flagged as exceptions. When invoked, the routine receives the necessary data, performs any required validation or transformation, and then inserts the processed rows into the target fact table. The implementation likely includes error‑handling constructs such as TRY…CATCH blocks to catch and log any issues that arise during the insert operation, ensuring that the load process can continue or fail gracefully while maintaining data integrity. Overall, the procedure provides a reusable, controlled mechanism for populating the fact dial exception call attempts table within the data warehouse environment.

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
    PROC["sp_insert_fact_dial_excpt_call_attempts "]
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
