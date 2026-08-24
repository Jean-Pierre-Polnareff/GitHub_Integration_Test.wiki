# sp_insert_mul_rpc_data

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_mul_rpc_data |

---

## Description

The stored procedure identifies call records that represent multiple successful contacts (RPCs) occurring on the same calendar day for a given telephone number, excluding interactions from certain call‑center sources, and inserts those records into a reporting table for further analysis. 

It begins by gathering call detail information from the fact call table for the period spanning the last thirty‑one days relative to a supplied reference date, restricting the data to rows marked as RPCs and to call centers that do not match a specific pattern.  Simultaneously, it pulls corresponding radius call records that satisfy the same date range and RPC flag, again filtering out the excluded call‑center names.  The two datasets are joined on their session identifiers, and the result is enriched with dimensional data from customer and client tables to obtain attributes such as customer identifier, client hierarchy, source system, and call timestamps.

Duplicate session entries are collapsed to a single row per session, after which the procedure aggregates by call date and telephone number to flag numbers that have more than one RPC on the same day.  For those flagged numbers, it retains all associated transaction details and assigns an attempt type—labeling the earliest occurrence as “First” and any subsequent ones as “Nth”.  Finally, it inserts these enriched rows into the target reporting table, ensuring that only records not already present (based on session identifier and a null fact‑ID check) are added, and stamps each insert with the current date‑time.  This process yields a consolidated view of multiple RPC events for analysis and reporting.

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
    PROC["sp_insert_mul_rpc_data"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.rpt_mulrpc_transctdata_new")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.rpt_mulrpc_transctdata_new | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
