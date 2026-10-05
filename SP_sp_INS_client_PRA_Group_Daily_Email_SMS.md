# sp_INS_client_PRA_Group_Daily_Email_SMS

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_client_PRA_Group_Daily_Email_SMS |

---

## Description

This stored procedure automates the daily aggregation and reporting of email and SMS activity for the PRA Group client within the CLIENT_ANALYTICS database. It begins by setting the processing date to yesterday and clearing any existing summary data for that date to ensure fresh processing. The procedure then gathers customer account information linked to the PRA Group stream from dimension tables. Separately, it processes SMS delivery records from the RadiusCall system for the target date, counting delivered and failed messages per account. Simultaneously, it aggregates email metrics (deliveries, unique opens, total opens, clicks) from the RPT_email_guid view for the same date and client stream. These two datasets are combined via a full outer join on date, client ID, and account number to create a unified daily summary, which is then inserted into the reporting table. The procedure includes validation checks: if no email or SMS activity is found for the date, it triggers alert emails to the data warehousing team. Finally, if valid data exists, it generates and emails a CSV attachment containing the detailed daily summary to designated stakeholders, facilitating consistent monitoring of client communication performance. The logic ensures data completeness, handles missing values through null substitution, and maintains a reliable historical record for analysis.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @StartDate | DATE |
| @EmailDataExists | INT |
| @tab | CHAR(1) |
| @query | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_INS_client_PRA_Group_Daily_Email_SMS"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_email_guid")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC5[("dbo.RPT_client_PRA_Group_Daily_Email_SMS")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_PRA_Group_Daily_Email_SMS")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_email_guid |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.RadiusCall |
| dbo.RPT_client_PRA_Group_Daily_Email_SMS |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_PRA_Group_Daily_Email_SMS | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
