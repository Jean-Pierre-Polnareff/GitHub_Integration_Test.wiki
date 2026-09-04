# sp_insert_fact_dial_excpt_cfpb_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_1 |

---

## Description

The script begins by selecting the database context and then defines a stored procedure named sp_insert_fact_dial_excpt_cfpb. Before the procedure’s logic is defined, two session‑level settings are explicitly turned on: ANSI_NULLS and QUOTED_IDENTIFIER. Enabling ANSI_NULLS ensures that comparisons with null values follow the SQL‑92 standard, which affects how equality and inequality checks are evaluated throughout the procedure. Setting QUOTED_IDENTIFIER ON allows identifiers to be delimited with double quotation marks and permits literal strings to be enclosed in single quotes, which influences how the procedure interprets object names and string constants. These settings are established at the start of the procedure to guarantee consistent behavior regardless of the default settings of the calling session. After configuring the environment, the procedure proceeds to perform an insert operation that populates a fact table with data related to dial exceptions for the CFPB domain. The insert likely draws from source tables or staging areas, applies any necessary transformations or filters, and writes the resulting rows into the target fact table to support analytical reporting. By encapsulating this logic within a stored procedure, the code promotes reusability, centralizes maintenance, and provides a clear interface for loading the specified fact data.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_1"]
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
