# sp_insert_mul_rpc_data_facs_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_mul_rpc_data_facs_1 |

---

## Description

The procedure begins by gathering call‑detail records from a fact table for the most recent thirty‑one days, using either a supplied date or the current date when none is provided. It filters out specific customer identifiers and ensures the data source matches a particular value. The selected rows are joined with customer and stream reference tables to enrich the call data with attributes such as the month‑end date, client hierarchy, and a flag indicating whether the call qualifies as an RPC. Phone numbers are normalized based on call direction, and the call start timestamp is assembled from date and time components.

Next, the routine removes duplicate entries for the same call history identifier, keeping a single record per call. It then aggregates the RPC flag by call start time and dialed phone number to pinpoint numbers that experienced more than one RPC on the same occasion. The detailed transactional information for those qualifying calls is retrieved, and a sequential attempt number is assigned to each record, labeling the earliest attempt as “First” and subsequent ones as “Nth”.

Finally, the prepared rows are inserted into a reporting table that tracks multiple RPC events, but only when the corresponding call history identifier does not already exist in the target, thereby preventing duplicate inserts. The insert operation also stamps each row with the current date and time for audit purposes.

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
    PROC["sp_insert_mul_rpc_data_facs_1"]
    SRC1[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.rpt_mulrpc_transctdata_new")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.TblClientStreams |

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
