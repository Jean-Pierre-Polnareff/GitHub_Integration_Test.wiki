# usp_RPT_calls_Acct_Worked_Monthly_ins_curr_Month_Prod

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_calls_Acct_Worked_Monthly_ins_curr_Month_Prod |

---

## Description

This stored procedure refreshes a monthly summary of accounts that were worked on by the organization for the most recent completed month. It begins by establishing a date value that represents the first day of the month preceding the current date. Using that date, the procedure first removes any existing rows from the target reporting table that correspond to that month, ensuring a clean slate for the new data. It then populates the table by aggregating call activity from two distinct fact sources.  

The first aggregation pulls records from a call‑history fact table, joining it to a date dimension to filter for the target month. It groups the results by client identifier and the month date, counting distinct customer identifiers to determine how many unique accounts were worked for each client, while labeling the CRM source as a fixed value and assigning a constant key for the source system.  

The second aggregation draws from a fact‑customer‑call table, linking it to date, customer, source‑system, and client dimensions. After restricting to the same month, it groups by month date, source‑system description, source‑system key, and client identifier, again counting distinct customer keys to capture accounts worked.  

The two result sets are combined with a UNION ALL operation and inserted into the reporting table, providing a consolidated monthly view of accounts worked across both data sources for the specified period. The procedure therefore maintains an up‑to‑date, month‑specific snapshot of account‑level call activity for reporting purposes.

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
    PROC["usp_RPT_calls_Acct_Worked_Monthly_ins_curr_Month_Prod"]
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
