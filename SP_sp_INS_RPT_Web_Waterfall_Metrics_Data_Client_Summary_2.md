# sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary_2 |

---

## Description

This stored procedure refreshes a summary table used for Power BI waterfall reporting by replacing recent metric records with newly derived data. It begins by establishing a date window, defaulting to the last seven days if no start date is supplied, and then removes any existing rows in the target table that fall within that window. The procedure then pulls raw metric data from a staging source, filtering out known internal IP addresses, and stores it in a temporary table for further processing. Separate temporary tables are built to map client identifiers to their hierarchical groupings and to enrich customer‑product relationships by joining dimension and mapping tables. Using these auxiliaries, the core metric set is joined to obtain client hierarchy details, stream information, product classifications, source‑system context, and derived fields that indicate login status and authentication level. The final result set, which combines the original metrics with all enriched attributes, is inserted into the reporting table, ensuring that the summary reflects the most recent activity for the specified period while maintaining a clean, deduplicated dataset for downstream analytics.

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
    PROC["sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary_2"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_Amex_ProductType-Product_Mapping")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomerProduct")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_Metrics_Data_Client_Summary")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_Amex_ProductType-Product_Mapping |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomerProduct |
| DW_MSTR_DM.dbo.DimSourceSystem |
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
