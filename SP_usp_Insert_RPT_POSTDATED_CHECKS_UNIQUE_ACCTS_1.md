# usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS_1 |

---

## Description

The stored procedure begins by ensuring a clean working environment, removing any existing temporary table that might hold intermediate results. It then constructs a dataset that combines information from two distinct sources related to post‑dated check transactions.  

From the first source, the procedure gathers details about each transaction, linking the check record to its associated customer, client, and relevant dates. It enriches this base data with employee and department information, and also brings in supplemental ownership data from an auxiliary lookup table. The rows are grouped by the various dimensional attributes—such as the client stream, employee, department, customer state, and the month dates for both the listing and the promised payment—while aggregating the promised payment amounts. A flag indicating the source system and a key identifying that system are also included, along with the import timestamp and any commission value attached to the client stream.  

A second, parallel query pulls a similar set of facts from a fact table that already contains dimensional keys. It joins to dimension tables for customer, client, dates, employee, and department, applying a filter that retains only those records whose promised‑payment date is on or after the current date and that have not been marked as broken. Like the first part, it groups by the same set of dimensional attributes, sums the promised‑payment amounts, and supplies placeholders for ownership‑related fields.  

The two result sets are combined with a UNION ALL operation, producing a unified temporary table that holds all unique account‑level post‑dated check information, complete with summed totals and descriptive attributes.  

Finally, the procedure empties the target reporting table and inserts the contents of the temporary table into it, refreshing the report with the latest aggregated data for downstream consumption. This process provides a consolidated view of post‑dated check activity across the organization’s customer base, suitable for analytical reporting and monitoring.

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
    PROC["usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS_1"]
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
