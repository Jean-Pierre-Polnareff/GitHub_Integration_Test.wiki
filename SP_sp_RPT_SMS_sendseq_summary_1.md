# sp_RPT_SMS_sendseq_summary_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_SMS_sendseq_summary_1 |

---

## Description

The stored procedure `sp_RPT_SMS_sendseq_summary` generates a report summarizing SMS performance by send sequence. It begins by clearing the target table and creating a temporary table (`#sms`) containing SMS delivery records filtered by specific result types and date ranges, enriched with customer/client details, balance groups, and a sequential rank of SMS sends per customer. Indexes are created on this table for optimization. Another temporary table (`#stop`) identifies the earliest opt-out date per customer from two sources: explicit 'Stop' responses and opt-out flags in phone records. Using `#sms` and `#stop`, a third table (`#stop_distro`) calculates, for each customer, the SMS send immediately preceding their first opt-out, then aggregates counts of these occurrences by client attributes, balance group, and send sequence. Similarly, payment-related tables (`#pay`, `#pay1`, `#pay_distro`) identify payments within two days of an SMS send, aggregate collections, and determine the SMS send immediately preceding each such payment, again aggregating by sequence. Two additional CTEs (`attempts` and `cl_attempts`) compute total SMS attempts per sequence and filter to clients with high volume (≥100,000 attempts). Finally, the procedure inserts into the target table by joining the attempt counts with the opt-out and payment distribution data, aligning on client, balance group, source system, and send sequence, to output metrics including attempts, opt-outs after each send, payments after each send, and associated total collections. This provides a sequence-level view of SMS efficacy in driving payments and avoiding opt-outs for high-volume clients.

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
    PROC["sp_RPT_SMS_sendseq_summary_1"]
    SRC1[("CLIENT_ANALYTICS.dbo.rpt_payment_detail")] --> PROC
    SRC2[("dw_mstr_dm.dbo.DimClient")] --> PROC
    SRC3[("dw_mstr_dm.dbo.DimCustomer")] --> PROC
    SRC4[("dw_mstr_dm.dbo.FactCustomerCall")] --> PROC
    SRC5[("dw_mstr_dm.dbo.RadiusCall")] --> PROC
    SRC6[("dw_mstr_dm.dbo.RadiusPhone")] --> PROC
    SRC7[("dw_mstr_dm.dbo.dimclient")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.RPT_SMS_sendseq_summary")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.rpt_payment_detail |
| dw_mstr_dm.dbo.DimClient |
| dw_mstr_dm.dbo.DimCustomer |
| dw_mstr_dm.dbo.FactCustomerCall |
| dw_mstr_dm.dbo.RadiusCall |
| dw_mstr_dm.dbo.RadiusPhone |
| dw_mstr_dm.dbo.dimclient |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.RPT_SMS_sendseq_summary | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
