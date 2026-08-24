# sp_insert_RPT_client_gold_unit_cost_report

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_client_gold_unit_cost_report |

---

## Description

The stored procedure builds a monthly cost‑and‑performance report for a set of gold‑related client segments. When invoked, it first determines the reporting period: if no date is supplied it uses the first day of the current month; otherwise it normalizes the supplied date to the first day of its month. Using that date as a cutoff, the procedure extracts customer records whose list date precedes the cutoff and whose client identifier falls within the defined gold categories. It joins these customers to outstanding balance and payment fact tables, applying filters that exclude certain payment types and test‑customer IDs, then groups the data by customer, client and list date to compute each account’s initial balance, applied payment amount and agency‑due amount.

From this intermediate result set the procedure derives several categorical columns: a market classification (primary, secondary, tertiary), a mid‑prime flag, and time‑interval buckets based on how many months have elapsed since the account’s list date relative to the reporting date. It then populates a target reporting table with multiple insert statements. The first insert summarizes metrics—account counts, placed and collected dollars, average balance, liquidation rates, cost and unit cost—for each market and time‑interval combination, excluding the “Other” bucket. Subsequent inserts add totals across intervals, and separate summaries for the mid‑prime segment, both with detailed interval breakdowns and overall totals. The report also stores a year‑month code derived from the reporting date. Overall, the procedure aggregates, cleanses and summarizes account‑level data to produce a periodic performance snapshot for gold‑client portfolios.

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
    PROC["sp_insert_RPT_client_gold_unit_cost_report"]
    SRC1[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.PAYMENT_FACT")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_gold_unit_cost_report")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.PAYMENT_FACT |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_gold_unit_cost_report | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
