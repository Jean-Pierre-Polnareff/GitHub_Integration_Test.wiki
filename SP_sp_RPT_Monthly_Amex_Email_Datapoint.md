# sp_RPT_Monthly_Amex_Email_Datapoint

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Monthly_Amex_Email_Datapoint |

---

## Description

The procedure begins by establishing a starting date that defines the earliest period of interest for the analysis. It then builds a temporary list of client identifiers, assigning each client to a hierarchical level (such as Primary, Secondary or Tertiary) based on a predefined set of codes and restricting the list to those originating from a specific source system.  

Next, a second temporary set is generated that aggregates monthly account counts for each client from an inventory performance table, joining the previously created client list and filtering records to a particular key source system. Only rows with a report month on or after the start date are retained, and the data are grouped by month and client to produce a summary of active accounts over time.  

A third temporary set is constructed to summarize email activity. It joins the email guidance table with the client list and a date dimension, limiting the rows to those sent on or after the start date and to a specific CRM source. For each client, level and month, it calculates totals for sent messages, unique recipients, opens, clicks and other engagement metrics, aggregating the raw counts while leaving several derived rates commented out.  

Finally, the procedure clears the target reporting table and inserts a combined result set that merges the email summary with the monthly account totals, matching on client and month. A timestamp indicating when the load occurred is added, and the rows are ordered for consistent presentation. The overall effect is to produce a monthly snapshot of Amex‑Latitude email performance alongside the corresponding account base for reporting purposes.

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
    PROC["sp_RPT_Monthly_Amex_Email_Datapoint"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_Active_Inv_Performance")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.RPT_email_guid")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_AXP_email_report")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_Active_Inv_Performance |
| CLIENT_ANALYTICS.dbo.RPT_email_guid |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimDate |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_AXP_email_report | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
