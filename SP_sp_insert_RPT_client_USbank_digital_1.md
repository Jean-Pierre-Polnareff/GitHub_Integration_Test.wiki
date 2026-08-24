# sp_insert_RPT_client_USbank_digital_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_client_USbank_digital_1 |

---

## Description

The stored procedure begins by enabling NOCOUNT to suppress row‑count messages. It then creates a temporary set that captures the month values for the most recent month based on the current date. Using this set, it removes existing rows from the target reporting table where the reporting month matches those captured months, effectively clearing data for the last two months.

Next, three separate common table expressions are built to aggregate digital‑channel activity for clients whose parent entity is ‘usbank’. The first expression summarizes email metrics: it counts emails sent, total opens, and opt‑outs, grouping by month and client identifier. The second expression derives SMS statistics: it tallies messages delivered or failed and counts opt‑out responses, again grouped by month and client. The third expression compiles web‑interaction data: it counts distinct sessions, payment‑related sessions, and aggregates monetary values for one‑time and recurring payments, also grouped by month and client.

Finally, the procedure performs a full outer join among the three expressions on month and client identifier, coalescing the month and client fields to ensure all clients appear even if they lack activity in one of the channels. The combined result set—containing the aggregated email, SMS, and web figures together with a timestamp of insertion—is inserted into the reporting table. This process refreshes the client‑level digital‑activity report for the specified period, replacing any prior data for those months.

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
    PROC["sp_insert_RPT_client_USbank_digital_1"]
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
