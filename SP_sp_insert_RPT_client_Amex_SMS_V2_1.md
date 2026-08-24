# sp_insert_RPT_client_Amex_SMS_V2_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_client_Amex_SMS_V2_1 |

---

## Description

This stored procedure refreshes SMS campaign performance data for the last 15 days in the RPT_client_Amex_SMS_V2 table. It begins by setting NOCOUNT ON and calculating a start date 15 days prior to the current date. The core logic involves multiple temporary tables to track SMS events, associated calls, conversions, and future promises.

First, it creates a #calls table containing outbound SMS records (from 'Amex Prime Click to SMS Outbound') and inbound SMS-related calls (from '103_Inbound_SMS') for Veldos client within the date range. It flags SMS delivery status, failures, stops, and service types.

Next, it builds #fcc_anycall to link delivered SMS to subsequent connected calls within 7 days, and #fcc_tfn to attribute inbound SMS responses to originating SMS messages. Duplicate assignments are resolved by keeping the closest temporal match. These are combined into #fcc for unified call attribution.

For conversion tracking, #conv_anycall finds payments within 15 days of RPC calls from #fcc_anycall, while #conv_tfn does the same for inbound SMS-attributed calls. Payment duplicates are similarly resolved, and results are merged into #conv. A #prom table calculates future promise dollars from payments made after the initial conversion.

Finally, it deletes existing records for the last 15 days in the target table and inserts refreshed aggregates. The insert groups by SMS date, client, source system, and hour, calculating sums for SMS metrics (delivered/failed/stopped), call metrics (connects/RPC/promises), conversion counts/values, and future promise dollars. The procedure concludes with permission grants for specific users/groups to view, execute, and alter the procedure.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @start | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_RPT_client_Amex_SMS_V2_1"]
    SRC1[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.FactCustomerPostdate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_Amex_SMS_V2")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.FactCustomerPostdate |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_Amex_SMS_V2 | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
