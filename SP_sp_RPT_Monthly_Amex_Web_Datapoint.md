# sp_RPT_Monthly_Amex_Web_Datapoint

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Monthly_Amex_Web_Datapoint |

---

## Description

The procedure begins by establishing a starting point in time for the analysis. It then creates a temporary list of client identifiers, assigning each to a hierarchical level (primary, secondary, or tertiary) based on a predefined set of values and filtering the master client dimension to those originating from a specific source system. Next, it builds another temporary table that aggregates monthly active‑investment performance data for the clients identified earlier, summing the number of accounts per client and month. A third temporary table is generated from web‑activity metrics, where it counts login attempts, successful logins, payer occurrences, and total payments for each client and month, applying filters on reference‑number prefix and capture date relative to the start point. After preparing these interim result sets, the procedure truncates a target reporting table and populates it by joining the web‑metrics table with the investment‑activity table on client identifier and month, inserting the combined fields—including client level, month, login counts, payer counts, payment totals, and account totals—along with a timestamp for when the load occurred. The final ordered output is organized by month, client identifier, and level before being written to the destination table. This sequence of steps prepares a consolidated monthly view of web engagement and investment activity for the specified client groups.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @start_mo | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_RPT_Monthly_Amex_Web_Datapoint"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_Active_Inv_Performance")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.RPT_email_guid")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    SRC6[("DW_MSTR_MR.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_AXP_web_report")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_Active_Inv_Performance |
| CLIENT_ANALYTICS.dbo.RPT_email_guid |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |
| DW_MSTR_MR.dbo.Web_Waterfall_Metrics_Data_Client |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_AXP_web_report | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
