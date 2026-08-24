# sp_insert_RPT_client_gold_unit_cost_report_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_client_gold_unit_cost_report_1 |

---

## Description

The procedure begins by normalizing the supplied date to the first day of its month, using the current month when no date is provided. It then gathers customer records for a predefined set of client identifiers, linking each customer to their most recent outstanding balance and to payment transactions that exclude certain types. The data is filtered to include only accounts listed before the normalized date and to exclude specific placeholder identifiers. Aggregated values such as initial balance, applied payment amount, and agency‑due amount are computed per customer and stored in a temporary table.

Next, any existing rows in the target report table that correspond to the normalized date are removed. The procedure then populates the report with several layers of summary information. First, it inserts rows grouped by market segment and time‑interval buckets, calculating counts of accounts, total placed and collected dollars, average balance, liquidation rates, cost, and derived unit cost. A second insert adds total‑level rows for each market segment, collapsing the time‑interval dimension. Similar summaries are produced for the mid‑prime subset, both broken out by time‑interval and as overall totals. Each insert includes derived year‑month and report‑date fields for traceability. The overall effect is to refreshes the report with consolidated metrics for gold‑tier client accounts across various market, time, and mid‑prime dimensions.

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
    PROC["sp_insert_RPT_client_gold_unit_cost_report_1"]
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
