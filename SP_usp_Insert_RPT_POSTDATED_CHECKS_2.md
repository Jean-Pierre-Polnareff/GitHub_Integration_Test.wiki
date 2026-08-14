# usp_Insert_RPT_POSTDATED_CHECKS_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_POSTDATED_CHECKS_2 |

---

## Description

The stored procedure builds a temporary result set that consolidates postdated check information from two source systems. First, it extracts data from a legacy table and joins it with customer, client, date, employee, and department lookup tables to enrich each record with attributes such as stream, parent, employee name, department, dates, and a charge‑off flag. A second SELECT statement pulls comparable data from a fact table and its associated dimension tables, applying a filter that retains only records whose promise due date is on or after the current date and that have not been marked as broken. The two result sets are united, producing a unified view that includes source identifiers, temporal buckets, payment amounts, ownership details, and indicator fields. After the temporary table is populated, the procedure truncates the target analytics table and inserts the combined rows, thereby refreshing the reporting table with the latest postdated check data for downstream analysis. This process ensures that the reporting table contains a clean, consolidated snapshot of postdated checks from both historical and fact‑based sources.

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
    PROC["usp_Insert_RPT_POSTDATED_CHECKS_2"]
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
    SRC13[("DW_MSTR_DM.dbo.TBL_Customer_PostDates")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC15[("DW_MSTR_DM.dbo.USBankRetail_Codes")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_POSTDATED_CHECKS")]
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
| DW_MSTR_DM.dbo.TBL_Customer_PostDates |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.USBankRetail_Codes |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_POSTDATED_CHECKS | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
