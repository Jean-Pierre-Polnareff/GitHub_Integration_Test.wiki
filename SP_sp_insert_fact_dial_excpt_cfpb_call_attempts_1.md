# sp_insert_fact_dial_excpt_cfpb_call_attempts_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_cfpb_call_attempts_1 |

---

## Description

The stored procedure is designed to populate a fact table that records dial‑exception events associated with Consumer Financial Protection Bureau (CFPB) call attempts. When executed, it gathers relevant data from source systems or staging areas that capture call activity, identifies records that meet exception criteria—such as calls that were blocked, dropped, or otherwise did not follow standard dialing procedures—and then inserts those exception records into the fact table. The procedure likely performs necessary transformations, such as applying business rules to classify the type of exception, normalizing timestamps, and ensuring referential integrity with dimension tables (e.g., date, agent, campaign). By doing so, it creates a consolidated, query‑friendly dataset that downstream reporting and analytical processes can use to monitor compliance, evaluate dialing performance, and investigate CFPB‑related issues. The routine may also include error handling to log any problems encountered during the insert operation, ensuring that data loads are reliable and that any anomalies are captured for further review. Overall, the procedure serves as an ETL step that transforms raw call‑attempt information into a structured fact set focused on dial exceptions for CFPB reporting purposes.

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
    PROC["sp_insert_fact_dial_excpt_cfpb_call_attempts_1"]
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
