# sp_ins_RPT_FACS_Client_Placement_History

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_RPT_FACS_Client_Placement_History |

---

## Description

This stored procedure builds a temporary data set that captures client placement information for the rolling eighteen‑month period ending with the current month. It begins by defining a common table expression that calculates the start date eighteen months prior to today. Using this date boundary, the procedure pulls customer records from the LU_CUSTOMER table and joins them to several reference and fact tables—including outstanding balances, date dimensions, client descriptions, client streams, AMP score suites, AMP score groupings, and letter activity—to assemble a comprehensive view of each placement. 

During the join process, the code creates a series of derived columns that categorize the time between charge‑off and list date into buckets (e.g., less than six months, six to twelve months, etc.), groups AMP scores into twenty‑point ranges, flags whether an account has ever been a previous payer or previous account, classifies balances into range bands, indicates if any work has been performed on the account, and notes whether a letter has been sent. Aggregation functions then compute counts of placements, total placement amounts, and totals for letter‑generated activity, all grouped by the dimensional attributes such as customer ID, state, list date, client details, stream, paper type, month identifier, and the various derived flags.

After populating the temporary table, the procedure truncates the target reporting table in the CLIENT_ANALYTICS schema and inserts the aggregated rows from the temporary table, thereby refreshing the reporting table with the latest eighteen‑month placement history for downstream reporting and analysis.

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
    PROC["sp_ins_RPT_FACS_Client_Placement_History"]
    SRC1[("DW_MSTR_DM.dbo.LETTER_FACT")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.LU_CLIENT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.Tbl_AMP_ScoreGrouping")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.Tbl_AMP_Score_Suite")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_FACS_Client_Placement_History")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.LETTER_FACT |
| DW_MSTR_DM.dbo.LU_CLIENT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.Tbl_AMP_ScoreGrouping |
| DW_MSTR_DM.dbo.Tbl_AMP_Score_Suite |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_FACS_Client_Placement_History | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
