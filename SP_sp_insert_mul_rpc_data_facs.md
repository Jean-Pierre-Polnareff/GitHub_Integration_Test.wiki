# sp_insert_mul_rpc_data_facs

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_mul_rpc_data_facs |

---

## Description

The procedure begins by gathering call‑history records from the source system for the preceding month, applying filters to exclude certain customer identifiers and to ensure the data originates from a specific source. It extracts relevant fields such as the call timestamp, phone number involved, call direction, duration, and a flag indicating whether the call was classified as an RPC. The data is then placed into a temporary result set where duplicate entries for the same call‑history identifier are removed, keeping only one record per identifier.

Next, the procedure identifies phone numbers that experienced more than one RPC on the same call start time by aggregating the RPC flag and retaining only those groups where the sum exceeds one. Using this list, it isolates the detailed transactional rows for each of those multiple‑RPC occurrences. A ranking is applied to each set of rows sharing the same phone number, ordering them by call start time to label the earliest occurrence as the first attempt and subsequent ones as additional attempts.

Finally, the procedure inserts the enriched records—including the derived attempt type, a static client name, and the current insertion timestamp—into a target table that stores multiple‑RPC transaction data. Before inserting, it checks that the call‑history identifier does not already exist in the target, thereby preventing duplicate entries. The overall effect is to capture and persist a historical log of instances where a single phone number generated multiple RPCs within a short time window, supporting further analysis of call patterns.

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
    PROC["sp_insert_mul_rpc_data_facs"]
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
