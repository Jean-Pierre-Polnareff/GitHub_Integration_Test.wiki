# sp_insert_RPT_Email_Optout_Excpt_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_Email_Optout_Excpt_1 |

---

## Description

The stored procedure is designed to capture and store email opt‑out exceptions for reporting purposes. It begins by removing any previously stored CRM‑level exception records that pertain to the previous day, ensuring that the tables are refreshed with the most recent data. Next, it builds a temporary set that pairs the target date (either supplied or derived as yesterday) with each source system, excluding a generic “Other” category. The procedure then isolates email activity records, filtering out test or warm‑up entries and limiting the data to a rolling window around the target date.

Using this cleaned email data, it joins with source‑system and customer‑email dimension tables to identify instances where an email was sent after a customer’s opt‑out date and the message was actually delivered. These rows constitute the opt‑out exception set. From this set, the procedure calculates a count of exceptions for each source system and date, and inserts the aggregated counts into a CRM‑level reporting table, but only when there were emails sent on that day.

Finally, the detailed exception records are inserted into a customer‑level reporting table, with logic that prevents duplicate entries by checking against existing rows. The overall effect is to maintain up‑to‑date, aggregated and detailed views of email opt‑out exceptions for analytical consumption.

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
    PROC["sp_insert_RPT_Email_Optout_Excpt_1"]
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
