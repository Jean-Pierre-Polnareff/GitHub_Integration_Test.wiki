# sp_ins_RPT_calls_for_callminer_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_ins_RPT_calls_for_callminer_1 |

---

## Description

This stored procedure populates a reporting table (RPT_calls_for_callminer) with call center interaction data for both non-FACS and FACS customer segments, focusing on calls lasting at least 30 seconds within the last 90 days. It begins by purging records older than 90 days from the target table to maintain relevant historical data. 

For non-FACS customers, it processes call records from FactCustomerCall, linking to date and customer dimensions. It identifies the most recent Right Party Contact (RPC) date, letter date, payment details (including same-day and prior payments), and email interactions occurring before each call. Similar logic applies to FACS customers using CALL_HISTORY_FACT and FACS-specific tables like LETTER_FACT and OUTSTANDING_BALANCE_FACT, with adjustments for FACS data structures (e.g., IsAdjRPC instead of IsRPC, different client stream tables).

The procedure then inserts combined data into the target table, including customer identifiers, call timestamps, derived flags (email presence, payment/promise indicators), last interaction dates (RPC, letter, email), financial details (balance, last payment amount), and contextual information (product type, creditor name, phone status). Temporary tables and indexed joins optimize performance for large datasets. The upload timestamp marks when each record was processed. The logic ensures only qualified calls (≥30 seconds) from the specified window contribute to the report, supporting call quality analysis and customer interaction tracking for the CallMiner system. 

Permissions grant view, execute, and alter rights to specific corporate users for procedure management and execution.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @call_date | DATETIME |
| @last24month | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_ins_RPT_calls_for_callminer_1"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_payment_detail")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.CUST_PHONE_HIST")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimCustomerEmail")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.LETTER_FACT")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.factcustomerletter")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_calls_for_callminer")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_payment_detail |
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.CUST_PHONE_HIST |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerEmail |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.LETTER_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.RadiusPhone |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.factcustomerletter |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_calls_for_callminer | DELETE, INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
