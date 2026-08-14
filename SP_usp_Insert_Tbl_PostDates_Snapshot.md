# usp_Insert_Tbl_PostDates_Snapshot

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_Tbl_PostDates_Snapshot |

---

## Description

The stored procedure begins by setting up error handling and opening a transaction. It first determines whether the current import represents the first load of the month by comparing the most recent import date with a calculated next‑snapshot month derived from the existing snapshot table. If the condition is met, it inserts a fresh snapshot of the day’s post‑date data into the DW_MSTR_DM.Tbl_PostDates_Snapshot table, enriching the raw post‑date records with month lookup values, customer state, and a timestamp of the insert.

Regardless of the snapshot insert, the procedure then refreshes the reporting table CLIENT_ANALYTICS.RPT_PostDates_History. It removes any existing rows that belong to the FACS source system (key source system = 4) and repopulates them with data drawn from the snapshot table for the last six months, joining to client, stream, date, employee, and dimension tables to surface attributes such as client stream, parent, trust ID, employee name, department description, and commission.

Next, the procedure performs an analogous check for non‑FACS data, using the reporting table’s own snapshot month values. When the non‑FACS condition is satisfied, it deletes all rows that are not FACS‑related and then inserts a six‑month window of data sourced from the DW_MSTR_DM.FactCustomerPostdate fact table, again joining to dimension tables for customer, client, date, employee, and department details. Throughout, all changes are enclosed in a transaction that is committed on success or rolled back and error details raised if any exception occurs.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @LastPDCImportDate | DATE | INPUT |
| @LastSnapshotMonth_nonFACS | DATE | INPUT |

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @ErrorMessage | NVARCHAR(4000) |
| @NextSnapshotMonth | DATE |
| @LastPDCImportDate | DATE |
| @NextSnapshotMonth_nonFACS | DATE |
| @LastSnapshotMonth_nonFACS | DATE |
| @cnt | INT |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_Insert_Tbl_PostDates_Snapshot"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDepartment")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerPostdate")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.LU_CLIENT")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.LU_DEPARTMENT")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.LU_EMPLOYEE")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.TBL_Customer_PostDates")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.USBankRetail_Codes")] --> PROC
    PROC --> TGT1[("DW_MSTR_DM.dbo.Tbl_PostDates_Snapshot")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.RPT_PostDates_History")]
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
| DW_MSTR_DM.dbo.Tbl_PostDates_Snapshot | INSERT |
| CLIENT_ANALYTICS.dbo.RPT_PostDates_History | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
