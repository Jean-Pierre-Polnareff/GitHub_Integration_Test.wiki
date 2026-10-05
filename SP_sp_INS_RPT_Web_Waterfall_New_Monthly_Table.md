# sp_INS_RPT_Web_Waterfall_New_Monthly_Table

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_RPT_Web_Waterfall_New_Monthly_Table |

---

## Description

The stored procedure populates a reporting table with a monthly summary of web waterfall metrics. It begins by accepting an optional start date; if none is supplied, it defaults to sixty days before the current date. All existing records in the target table that fall on or after this start date are removed to make way for fresh data. The procedure then extracts a slice of the source metrics table for the same date range into a temporary work table and indexes it on session identifier for performance. 

Next, it builds a series of temporary tables that isolate sessions belonging to specific marketing or interaction channels—such as SMS, email, unspecified campaigns, and various user actions like login outcomes, payment attempts, and instrument usage. Special handling resolves cases where a session appears in both the SMS and email tables by retaining only the record with the latest capture time and assigning the appropriate channel label. 

Using these channel‑specific tables, the procedure unions together all relevant metric rows, assigning each a descriptive campaign name and a numeric order that reflects the intended waterfall sequence. The final result set, enriched with the campaign label and order, is inserted into the destination reporting table, thereby providing a consolidated, chronologically ordered view of web waterfall activity for the specified period. This enables downstream reporting and analysis of user journeys and conversion funnels.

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
    PROC["sp_INS_RPT_Web_Waterfall_New_Monthly_Table"]
    SRC1[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table-----------------------------------------------------")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table----------------------------------------------------- | INSERT |
| CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
