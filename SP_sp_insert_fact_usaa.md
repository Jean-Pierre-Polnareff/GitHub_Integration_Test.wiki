# sp_insert_fact_usaa

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_usaa |

---

## Description

The stored procedure begins by suppressing row‑count messages to improve performance. It then removes records from a reporting table that are newer than a calculated cutoff date, which is based on either a supplied datetime value or the current system date minus thirty‑one days. This step ensures that any existing data for the most recent thirty‑one day window is cleared before fresh data is loaded.  

Next, the procedure builds a temporary result set by extracting call‑detail information from a fact table, joining it with a date dimension to obtain month‑level attributes and left‑joining a client‑stream lookup to capture stream and parent‑client details. The query filters the source data to include only rows associated with a specific parent client and excludes inbound calls, while also limiting the date range to the same thirty‑one day window used for the delete operation. Aggregations are performed to compute totals such as call volume, connected calls, RPC counts, promise counts, and promised amounts, and several derived columns are added to flag RPC‑payment events, identify the source system, and timestamp the load.  

Finally, the aggregated rows from the temporary set are inserted into the target reporting table, repopulating it with the refreshed thirty‑one day summary. The procedure then concludes, leaving the reporting table ready for downstream consumption.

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
    PROC["sp_insert_fact_usaa"]
    SRC1[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.rpt_client_usaa_chf")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.rpt_client_usaa_chf | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
