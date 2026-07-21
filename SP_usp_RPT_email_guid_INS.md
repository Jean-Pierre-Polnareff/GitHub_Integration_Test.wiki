# usp_RPT_email_guid_INS

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_email_guid_INS |

---

## Description

The stored procedure `usp_RPT_email_guid_INS` processes email activity data from the `Radius_EmailReportData` table to update or insert summarized records into the `RPT_email_guid` table within the `CLIENT_ANALYTICS` database. It begins by identifying relevant GUIDs based on a replay date or defaulting to the last 60 days of data. For these GUIDs, it aggregates email events (sends, opens, clicks, spam reports, opt-outs) and calculates metrics like delivery status, bounces, and scrubbing actions. The procedure links email opens to payment data within a 15-day window, adjusting for non-sufficient funds (NSF) transactions, to compute payment-related metrics such as payer counts and payment amounts. It then consolidates this data into a temporary table (`#inserts`), grouping by key dimensions like send date, CRM system, client, and GUID. Finally, it updates existing records in `RPT_email_guid` where any metric has changed and inserts new records for GUIDs not already present, ensuring the report table reflects the latest email activity and associated payment outcomes. The overall purpose is to maintain an accurate, up-to-date summary of email campaign performance and its financial impact.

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
    PROC["usp_RPT_email_guid_INS"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.PAYMENT_FACT")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.Radius_EmailReportData")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC9[("dw_mstr_dm.dbo.Radius_EmailReportData")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_email_guid")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.PAYMENT_FACT |
| DW_MSTR_DM.dbo.Radius_EmailReportData |
| DW_MSTR_DM.dbo.TblClientStreams |
| dw_mstr_dm.dbo.Radius_EmailReportData |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_email_guid | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
