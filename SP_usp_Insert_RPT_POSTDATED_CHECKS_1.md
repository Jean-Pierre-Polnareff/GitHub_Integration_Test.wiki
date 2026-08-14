# usp_Insert_RPT_POSTDATED_CHECKS_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_POSTDATED_CHECKS_1 |

---

## Description

This stored procedure consolidates post‑dated check information from two distinct data sources into a single reporting table. It begins by ensuring a clean working environment, dropping any existing temporary table named #t. The first SELECT block pulls data from a set of legacy tables—customer postdate records, customer and client lookup tables, date dimensions, client streams, employee and department tables, and a USBank retail codes table—joining them on key identifiers to gather fields such as source system identifiers, client streams, parent hierarchies, employee details, department descriptions, customer and client IDs, trust IDs, list and promise dates, batch and posting month indicators, payment amounts, an owner identifier derived from the USBank table, import timestamps, and a charge‑off flag. The second SELECT block mirrors this structure but reads from a fact table and associated dimension tables in the data model, applying a filter to include only records where the promise date is on or after the current date and the date broken field is null, while substituting null for the trust ID and owner identifier where appropriate. The results of both queries are combined using a UNION operator and inserted into the temporary table. Finally, the procedure truncates the target reporting table RPT_POSTDATED_CHECKS in the CLIENT_ANALYTICS database and populates it with the aggregated data from the temporary table, thereby refreshing the report with the latest post‑dated check details from both source systems.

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
    PROC["usp_Insert_RPT_POSTDATED_CHECKS_1"]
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
