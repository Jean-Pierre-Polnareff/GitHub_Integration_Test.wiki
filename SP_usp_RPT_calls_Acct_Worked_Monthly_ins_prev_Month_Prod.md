# usp_RPT_calls_Acct_Worked_Monthly_ins_prev_Month_Prod

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_calls_Acct_Worked_Monthly_ins_prev_Month_Prod |

---

## Description

This stored procedure refreshes a monthly summary table that tracks the number of distinct accounts worked by clients for a specific month, but only when the current date falls within the first seven days of a month. When that condition is met, the procedure first removes any existing rows in the target table that correspond to the month immediately preceding the current month. It then repopulates that table with fresh data drawn from two separate fact tables in the data warehouse.

The first data source pulls call‑history records, joining them to a date dimension to isolate records whose call date falls within the target month. It aggregates the distinct customer identifiers per client, tags the source as a fixed CRM value, and assigns a constant source‑system key. The second data source draws from a fact table of customer calls, linking to date, customer, source‑system, and optional client dimensions. It similarly counts distinct customers per client for the same month, preserving the source‑system description and key from the dimension tables.

The results of both queries are combined with a UNION operation, ensuring that all relevant account‑worked counts from the two source systems are captured. The final insert loads the aggregated month‑date, CRM identifier, source‑system key, client identifier, and the distinct account count into the reporting table, thereby providing an up‑to‑date monthly snapshot for downstream reporting processes. No further actions are performed if the day‑of‑month condition is not satisfied.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @cal_dt | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_RPT_calls_Acct_Worked_Monthly_ins_prev_Month_Prod"]
    SRC1[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Calls_Acct_Worked_Monthly")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.LU_DATE |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Calls_Acct_Worked_Monthly | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
