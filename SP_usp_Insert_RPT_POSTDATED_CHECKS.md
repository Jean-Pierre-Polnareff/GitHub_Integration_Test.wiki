# usp_Insert_RPT_POSTDATED_CHECKS

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_POSTDATED_CHECKS |

---

## Description

The stored procedure is designed to populate a reporting table with consolidated post‑dated check information drawn from multiple source tables within the DW_MSTR_DM schema. It begins by ensuring a clean working environment, dropping any existing temporary table named #t and then constructing a result set that combines data from two distinct sources using a UNION operation. 

The first SELECT pulls post‑dated check records from the TBL_Customer_PostDates fact table and enriches them with related dimension data such as customer, client, list‑date, promise‑payment date, employee, department, and an external USBank retail code lookup. It derives calculated fields like batch month, post‑date month, employee full name, department description, and a charge‑off indicator. 

The second SELECT mirrors this structure but reads from the FactCustomerPostdate fact table and its associated dimension tables (DimCustomer, DimClient, DimDate, DimEmployee, DimDepartment), applying a filter that retains only records whose promise‑due date is on or after the current date and where the date broken flag is null. 

After assembling the unified dataset in the temporary table #t, the procedure truncates the target reporting table RPT_POSTDATED_CHECKS in the CLIENT_ANALYTICS database and inserts the combined rows, thereby refreshing the report with the latest post‑dated check details for downstream analysis. The procedure concludes by terminating the batch.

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
    PROC["usp_Insert_RPT_POSTDATED_CHECKS"]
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
