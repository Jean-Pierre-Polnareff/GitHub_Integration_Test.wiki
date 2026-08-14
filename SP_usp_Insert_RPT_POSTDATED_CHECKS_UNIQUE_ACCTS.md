# usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS |

---

## Description

The stored procedure prepares a consolidated dataset of post‑dated check information for reporting purposes. It begins by ensuring a temporary work table does not already exist, dropping it if necessary. Two separate queries are then executed and their results combined with a UNION operation. The first query pulls data from a legacy customer post‑dates table, joining it with lookup tables for customers, clients, dates, streams, employees, departments, and a supplemental USBank retail codes table to enrich each record with descriptive attributes such as stream, employee name, department, trust identifier, and owner information. It aggregates the promise payment amounts by the grouped attributes and includes the import date and commission values. The second query draws from a fact table of customer postdates, linking it to dimension tables for source system, customer, client, dates, employee, and department to obtain comparable descriptive fields. It filters rows to consider only future or today’s promise due dates where the record is not marked as broken, aggregates the promised amounts, and supplies placeholder values for fields that are not available in this source. After the union, the procedure truncates the target reporting table to remove any existing data and inserts the combined result set from the temporary table, thereby refreshing the report with the latest unique account‑level post‑dated check details. The operation concludes by cleaning up the temporary table.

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
    PROC["usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS"]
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
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_POSTDATED_CHECKS_UNIQUE_ACCTS")]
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
| CLIENT_ANALYTICS.dbo.RPT_POSTDATED_CHECKS_UNIQUE_ACCTS | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
