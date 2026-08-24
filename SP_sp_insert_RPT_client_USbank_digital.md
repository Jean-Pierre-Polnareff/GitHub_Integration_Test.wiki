# sp_insert_RPT_client_USbank_digital

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_client_USbank_digital |

---

## Description

This stored procedure refreshes a reporting table that aggregates digital‑channel activity for clients belonging to a specific parent entity. It begins by defining a temporary set of month values covering the most recent two calendar months, which determines the period of data to be processed. The procedure then removes any existing rows in the target report that correspond to those months, ensuring a clean slate for the new data.

Next, three separate aggregations are built. The first captures email metrics—counts of messages sent, opened, and opted‑out—by joining email transaction logs with client stream and date dimensions, filtering to the relevant parent. The second aggregation derives SMS metrics, counting delivered or failed messages and consumer‑initiated opt‑outs from a call‑detail table, again applying the same parent filter and date constraints. The third aggregation summarizes web activity, tallying sessions, payment‑related sessions, and associated dollar amounts from a web‑metrics table, linked to client and date dimensions and limited to the same parent.

Finally, the three result sets are combined using full outer joins on month and client identifiers, allowing any combination of email, SMS, or web data to be represented. The combined rows are inserted into the reporting table together with a timestamp indicating when the load occurred. The overall effect is to replace the last two months of consolidated digital‑channel statistics for the specified parent with freshly calculated values.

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
    PROC["sp_insert_RPT_client_USbank_digital"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_email_guid")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    SRC5[("dw_mstr_dm.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.RPT_client_USbank_digital")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_email_guid |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |
| dw_mstr_dm.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.RPT_client_USbank_digital | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
