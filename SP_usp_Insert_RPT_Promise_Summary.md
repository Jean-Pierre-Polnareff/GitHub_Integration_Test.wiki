# usp_Insert_RPT_Promise_Summary

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_Promise_Summary |

---

## Description

The procedure begins by ensuring a clean working environment, removing any existing temporary table that might hold intermediate results. It then constructs a temporary result set by pulling data from two distinct source queries that are combined with a UNION operation. Each source gathers promise‑related information, enriching it with contextual details such as the batch month, source system identifier, client reference, customer state, a charge‑off age classification, and a balance‑range grouping. The combined data is subsequently aggregated, grouping by the batch month, source system, client identifier, customer state, charge‑off category, and balance range. For each group the procedure calculates the total number of promise records, the count of distinct customers associated with those promises, the summed value of all promised payments, and the summed value of promises whose payment date falls within the current month. After the aggregation is complete, the procedure clears the target reporting table by removing all existing rows and then inserts the newly computed summary rows into that table, thereby refreshing the report with the latest aggregated promise information. This workflow provides a consolidated view of promise activity segmented by key business dimensions for downstream reporting and analysis.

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
    PROC["usp_Insert_RPT_Promise_Summary"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDepartment")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerPostdate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.LU_CLIENT")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.LU_DEPARTMENT")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.LU_EMPLOYEE")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.TBL_Customer_PostDates")] --> PROC
    SRC15[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC16[("DW_MSTR_DM.dbo.USBankRetail_Codes")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Promise_Summary")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimDepartment |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerPostdate |
| DW_MSTR_DM.dbo.LU_CLIENT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.LU_DEPARTMENT |
| DW_MSTR_DM.dbo.LU_EMPLOYEE |
| DW_MSTR_DM.dbo.OUTSTANDING_BALANCE_FACT |
| DW_MSTR_DM.dbo.TBL_Customer_PostDates |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.USBankRetail_Codes |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Promise_Summary | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
