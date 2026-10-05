# sp_ins_Web_Waterfall_Visits_by_Source_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_Web_Waterfall_Visits_by_Source_2 |

---

## Description

This stored procedure processes web traffic and campaign data to populate a analytics table with visit and conversion metrics segmented by marketing source. It begins by establishing a 60-day date range for data processing, clearing existing records in the target table within this window. The core workflow involves extracting raw web interaction data from a source system, then classifying user sessions into distinct campaign categories (Email, SMS, or Generic) based on UTM parameters and specific event keys. Special handling resolves overlapping Email/SMS sessions by attributing them to a combined category to prevent double-counting in subsequent aggregations. The procedure then enriches session data with campaign labels and priority ordering before performing temporal and dimensional aggregation. Key metrics calculated include unique session counts, payment values, and specific event tallies (successful/failed logins, payment processing stages) by joining with a reference dimension for web event categorization. Finally, the aggregated results—grouped by date, source system, client identifier, campaign type, and campaign priority—are inserted into the destination analytics table for reporting purposes. This enables analysis of marketing effectiveness across channels while maintaining data integrity through deduplication and structured attribution logic.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @startdate | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_ins_Web_Waterfall_Visits_by_Source_2"]
    SRC1[("Analytics_2017.dbo.DimWebKey")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Web_Waterfall_Visits_by_Source-----------------------------------------------------------")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.Web_Waterfall_Visits_by_Source")]
```

---

## Read Tables

| Table |
|-------|
| Analytics_2017.dbo.DimWebKey |
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Web_Waterfall_Visits_by_Source----------------------------------------------------------- | INSERT |
| CLIENT_ANALYTICS.dbo.Web_Waterfall_Visits_by_Source | DELETE, INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
