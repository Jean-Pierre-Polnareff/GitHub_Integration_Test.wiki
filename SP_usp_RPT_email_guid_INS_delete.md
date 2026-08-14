# usp_RPT_email_guid_INS_delete

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_email_guid_INS_delete |

---

## Description

This stored procedure refreshes a reporting table that aggregates email‑campaign activity for each unique identifier. It begins by gathering all distinct identifiers that have recorded activity after a specified cutoff date—either the supplied date or a default window of the past sixty days. Using that set, it builds several temporary tables that summarize various actions such as sends, bounces, opt‑outs, whitelist scrubs, opens, clicks, spam marks, and payments linked to those opens within a fifteen‑day window. The procedure then combines these summaries to compute metrics including total requested emails, successful deliveries, unique opens, clicks, payments, and payer counts, while also capturing the earliest send date for each campaign and file combination. After calculating the aggregates, it updates any existing rows in the target reporting table where values have changed and inserts new rows for identifiers that are not yet present. The result is an up‑to‑date snapshot of email engagement and conversion statistics ready for downstream reporting.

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
    PROC["usp_RPT_email_guid_INS_delete"]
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
