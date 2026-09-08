# sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary |

---

## Description

The procedure begins by accepting an optional date value; if none is supplied it defaults to seven days prior to the current date. It then removes any existing rows in the target reporting table that fall on or after this date to refresh the data set. Next, it builds several temporary staging tables. The first staging table extracts raw web‑waterfall metrics from a source system, filtering out a predefined set of internal IP addresses and restricting rows to the date window. A second staging table gathers client hierarchy information from a dimension table, combining two sources to produce a unified view of client, parent group, stream, and source system. A third staging table translates numeric source‑system codes into descriptive labels and joins product‑type details from another dimension, enriching the customer‑product relationship.  

After creating indexes on the temporary tables to speed subsequent joins, the procedure combines the metric data with the client and product staging tables, applying a series of transformations: certain metric keys are remapped, login‑status flags are derived from source‑system values, and client‑parent fields are supplied with fall‑back values when missing. The resulting rows, which include the original metrics plus the enriched attributes, are finally inserted into the reporting table. The overall effect is to refresh a summarized, client‑centric view of web‑waterfall metrics for Power BI consumption, using only recent data and excluding known internal traffic.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @startdate | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_Amex_ProductType-Product_Mapping")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomerProduct")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_Metrics_Data_Client_Summary")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_Amex_ProductType-Product_Mapping |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomerProduct |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_Metrics_Data_Client_Summary | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
