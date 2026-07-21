# usp_RPT_email_firstmo_unq_ins

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_email_firstmo_unq_ins |

---

## Description

This stored procedure refreshes a reporting table that summarizes email activity for the first month after each email is sent. It begins by removing all existing rows from the target table to ensure the data set is rebuilt from scratch. Then it populates the table with aggregated metrics derived from a source view that links each email to its first‑send date and a dimension date table. The aggregation groups records by the month of the first send, the client name, the CRM system, and the client identifier. For each group it calculates the number of distinct accounts that received an initial email and then breaks those accounts down by various engagement flags—such as whether the account requested the email, passed whitelist or opt‑out scrubbing, had a valid email address, was successfully sent, bounced, delivered, opened, opted out, was marked as spam, or clicked a link. It also counts distinct accounts that made a payment and sums the total payment amount associated with the group. The result is a snapshot of unique‑account email performance and financial outcomes for each month‑client‑CRM combination, which can be used for downstream reporting and analysis. The procedure is then made executable by a designated security principal.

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
    PROC["usp_RPT_email_firstmo_unq_ins"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_email_guid")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_email_firstmo_unq")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_email_guid |
| DW_MSTR_DM.dbo.DimDate |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_email_firstmo_unq | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
