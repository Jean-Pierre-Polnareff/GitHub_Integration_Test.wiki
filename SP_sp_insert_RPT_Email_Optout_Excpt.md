# sp_insert_RPT_Email_Optout_Excpt

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_Email_Optout_Excpt |

---

## Description

The procedure begins by removing any existing rows from the CRM‑level exception table that pertain to the previous day’s data, ensuring a clean slate for the new load. It then determines the target date (either the supplied end date or, if omitted, yesterday’s date) and builds a temporary list of source systems, excluding the “Other” system. Next, it pulls email‑guid records, filtering out warm‑up test entries and limiting the set to the last month relative to the start date (or the current date when the start date is not provided).  

From this email set, the procedure identifies opt‑out exceptions by joining to customer‑email dimension records where the opt‑out date is not null, the send date occurs after the opt‑out date, and the email was actually sent. It also excludes first‑party client codes as indicated by a lookup table.  

The identified exceptions are aggregated to produce a count per CRM system and target date. Simultaneously, a summary of total emails sent per CRM and date is computed. Using these two aggregates, the procedure inserts rows into the CRM‑level reporting table, inserting zero counts when no exceptions are found but only for CRMs that actually sent email.  

Finally, the detailed exception records are inserted into a customer‑level reporting table, with a left‑join check to avoid duplicating rows that already exist. The overall flow therefore refreshes daily exception counts and detailed exception lists for email opt‑out scenarios across all source systems.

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
    PROC["sp_insert_RPT_Email_Optout_Excpt"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_email_guid")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomerEmail")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Email_Optout_Excpt_CRM_level_Count")]
    PROC --> TGT2[("client_analytics.dbo.RPT_Email_Optout_Excpt_Customer_level")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_email_guid |
| CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable |
| DW_MSTR_DM.dbo.DimCustomerEmail |
| DW_MSTR_DM.dbo.DimSourceSystem |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Email_Optout_Excpt_CRM_level_Count | DELETE, INSERT |
| client_analytics.dbo.RPT_Email_Optout_Excpt_Customer_level | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
