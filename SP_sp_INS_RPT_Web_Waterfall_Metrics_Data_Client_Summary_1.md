# sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary_1 |

---

## Description

This stored procedure refreshes a summary table used for Web Waterfall metrics in Power BI reporting by processing and aggregating client interaction data from source systems. It begins by establishing a date range, defaulting to the last seven days if no start date is provided. The procedure then removes existing summary data within this date range to prepare for fresh insertion.

The core processing involves three temporary tables. First, it extracts raw web metrics data from a source table, filtering by date and excluding specific internal IP addresses. Second, it builds a client mapping table by combining client dimension data from two sources to standardize client hierarchy and stream information. Third, it creates a customer-product mapping table linking customer-product relationships with source system details and product classifications.

These temporary tables are then joined to enrich the raw metrics data with client hierarchy, product information, and source system context. The join operations add derived fields such as login status (authenticated/unauthenticated), CRM source, and standardized client attributes. Key transformations include consolidating specific failed login keys into a single category and converting customer IDs to varchar format for consistency.

The final step inserts the transformed and enriched dataset into the target reporting table. This table contains comprehensive metrics including counts, payment details, device/browser information, UTM parameters, and hierarchical client data. The procedure ensures the reporting table contains only current, cleaned data within the specified date range for accurate Power BI visualization of web waterfall metrics related to client interactions. The use of NOLOCK hints indicates prioritization of query performance over absolute data consistency during the extraction phase.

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
    PROC["sp_INS_RPT_Web_Waterfall_Metrics_Data_Client_Summary_1"]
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
