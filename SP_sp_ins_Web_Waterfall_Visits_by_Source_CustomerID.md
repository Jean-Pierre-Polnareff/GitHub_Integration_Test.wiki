# sp_ins_Web_Waterfall_Visits_by_Source_CustomerID

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_Web_Waterfall_Visits_by_Source_CustomerID |

---

## Description

This stored procedure refreshes a reporting table that aggregates web‑traffic metrics by source, campaign and customer over the most recent two‑month window. It begins by establishing a start date that defaults to sixty days prior to the current date if none is supplied, then removes any existing rows in the target table that fall on or after that date to prepare for a fresh load. The procedure pulls raw web‑waterfall data from a staging source, restricting it to the same date range, and creates several temporary tables to isolate sessions associated with specific marketing channels—namely SMS, email and a generic bucket for unattributed traffic. When a session contains both email and SMS tags, the logic resolves the conflict by assigning the channel based on the most recent interaction within that session, adjusting the temporary tables accordingly. After channel assignment, the data is unified through a series of union operations that label each record with its respective campaign type, order and campaign name. The unified set is then joined to a dimension table to translate key values into meaningful categories such as successful logins, failed logins and payment outcomes. Finally, the procedure aggregates the metrics—counting distinct sessions, summing payment amounts, and totalling the various event types—grouped by date, source system, client, customer, campaign and its order, and inserts the summarized rows into the destination reporting table. This process yields a clean, de‑duplicated view of web‑visit activity attributed to the appropriate marketing sources for downstream analysis.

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
    PROC["sp_ins_Web_Waterfall_Visits_by_Source_CustomerID"]
    SRC1[("Analytics_2017.dbo.DimWebKey")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Web_Waterfall_Visits_by_Source_CustomerID-----------------------------------------------------------")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.Web_Waterfall_Visits_by_Source_CustomerID")]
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
| CLIENT_ANALYTICS.dbo.Web_Waterfall_Visits_by_Source_CustomerID----------------------------------------------------------- | INSERT |
| CLIENT_ANALYTICS.dbo.Web_Waterfall_Visits_by_Source_CustomerID | DELETE, INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
