# sp_ins_client_usbank_firstrpc_day

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_client_usbank_firstrpc_day |

---

## Description

This stored procedure processes client call and payment data to identify first right-party contact (RPC) events and associated payments for specific US Bank clients. It begins by setting NOCOUNT ON to suppress row-count messages. A temporary table #unq_day is created containing distinct call dates and customer IDs for clients UBN8, UBN9, UBN11, and UBN12, filtered to RPC events (RIGHT_PARTY_CONTACT='Y') within the last 365 days starting from December 1, 2019. Indexes are created on customer_id and min_call_date (which equals call_date due to grouping) for optimization. The target table CLIENT_ANALYTICS.dbo.client_usbank_firstrpc_day is then truncated.

A CTE named w_pay is defined to analyze payment proximity to first RPC events. It left-joins #unq_day with CALL_HISTORY_FACT to find prior RPC calls (before the current call date) and with PAYMENT_FACT to capture payments made on the same day or the next day relative to the call date. For each customer-call date combination, it calculates the most recent prior RPC call date (max_prev) and the total payment amount applied within the payment window.

The final insertion into the target table aggregates data by call date. It counts:
- Total unique RPCs (unq_rpcs) as distinct customer IDs per call date
- Unique first RPCs (unq_first_rpcs) as customer IDs with no prior RPC calls (indicated by null chf_customer_id)
- Unique first RPCs with payments (unq_first_rpcs_w_pay) as first RPCs where payment_amt_applied exceeds zero

This provides daily metrics on initial customer contact effectiveness and immediate payment conversion for the specified US Bank client portfolio over the rolling 12-month window. The procedure supports analytics tracking of outreach campaign performance and payment behavior patterns.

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
    PROC["sp_ins_client_usbank_firstrpc_day"]
    SRC1[("dw_mstr_dm.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("dw_mstr_dm.dbo.PAYMENT_FACT")] --> PROC
    SRC3[("dw_mstr_dm.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.client_usbank_firstrpc_day")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.client_USBank_firstRPC_day")]
```

---

## Read Tables

| Table |
|-------|
| dw_mstr_dm.dbo.CALL_HISTORY_FACT |
| dw_mstr_dm.dbo.PAYMENT_FACT |
| dw_mstr_dm.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.client_usbank_firstrpc_day | INSERT |
| CLIENT_ANALYTICS.dbo.client_USBank_firstRPC_day | TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
