# usp_RPT_Client_KPI_ScoreCard_ins

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_Client_KPI_ScoreCard_ins |

---

## Description

This stored procedure builds a comprehensive client‑level key performance indicator (KPI) scorecard for a defined reporting window. It begins by establishing a start date, defaulting to the first day of the month twelve months prior when no explicit start date is supplied. Using that date range, the procedure creates a series of temporary tables that each capture a distinct dimension of client activity: one table enumerates every client‑month combination to serve as the base grid, while others aggregate placement volumes, call metrics, payment details, active inventory counts, email outreach, and letter dispatches from various source systems. Each temporary table is indexed on the relevant date, source system, and client identifiers to optimize subsequent joins. The procedure then left‑joins all of these auxiliary tables to the base grid, aligning records by month, source system, and client ID to assemble a unified fact set. Finally, the consolidated result set is inserted into a permanent reporting table after truncating any existing data, ensuring the table reflects the latest KPI snapshot for downstream reporting and analysis. The overall flow orchestrates data extraction, transformation, aggregation, and loading to deliver a ready‑to‑query scorecard of client performance across multiple channels.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @ReportStartDate | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_RPT_Client_KPI_ScoreCard_ins"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_Active_Inv_Performance")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.RPT_CallActivity")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.RPT_Calls_Acct_Worked_Monthly")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.RPT_email_daily")] --> PROC
    SRC5[("CLIENT_ANALYTICS.dbo.RPT_payment_detail")] --> PROC
    SRC6[("CLIENT_ANALYTICS.dbo.vw_ClientMapping_MergeGroups")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.LETTER_FACT")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC15[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Client_KPI_ScoreCard")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_Active_Inv_Performance |
| CLIENT_ANALYTICS.dbo.RPT_CallActivity |
| CLIENT_ANALYTICS.dbo.RPT_Calls_Acct_Worked_Monthly |
| CLIENT_ANALYTICS.dbo.RPT_email_daily |
| CLIENT_ANALYTICS.dbo.RPT_payment_detail |
| CLIENT_ANALYTICS.dbo.vw_ClientMapping_MergeGroups |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.LETTER_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Client_KPI_ScoreCard | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
