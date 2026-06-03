# DW_Daily_Stage_Customer

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | DW_Daily_Stage_Customer |
| Project | CallMiner |
| Created By | CORP\vladislav.pilipets |
| Created Date | 11/8/2019 12:21:37 AM |
| Last Modified Version | 15.0.1100.123 |

---

## Description

The package orchestrates a daily process that refreshes customer‑related dimension data in the data warehouse. It begins by ensuring the environment is set to production mode, then prepares the staging area by cleaning and organizing temporary tables. Next, a series of stored procedures are executed to update reference tables such as customer lookup values, user‑specific mappings, and transaction‑related reference data. Once these supporting tables are current, the core workflow extracts customer information from source systems, applies business rules to standardize names, addresses, identifiers, and status codes, and consolidates related details such as balances, general information, co‑maker data, and debtor status. The transformed records are then loaded into the staging layer where they undergo validation and deduplication before being moved into the final customer dimension tables in the data mart. Throughout the run, the package logs its progress and handles any errors that arise, ensuring that the customer dimension reflects the most recent and accurate picture of customer data for downstream reporting and analytics.

---

## Variables

_No variables._

---

## Connections

| Name | Type | Connection String |
|------|------|------------------|
| DW_MSTR_DM | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{17FC |
| DW_MSTR_DM OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| DW_STAGING | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{A8FD |
| DW_STAGING OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |

---

## File Sources

_No file sources._

---

## Control Flow

```mermaid
flowchart TD
    N0["DW_Setting to Production
Execute SQL Task"]
    N1["Pre-Customer updates
Sequence Container"]
    N2["sp_InsertLU_CUSTOMER
Execute SQL Task"]
    N3["Staging Container
Sequence Container"]
    N3 -->|"Success"| N1
    N0 -->|"Success"| N3
    N1 -->|"Success"| N2
```

---

## Data Flow

_No data flow tasks._

---

## Execute SQL Tasks

### DW_Setting to Production

```sql
UPDATE DW_SETTING SET DW_SETTING_VALUE = 1 WHERE DW_SETTING_NAME = 'IsProductionDeployment'
```

### sp_UpdateCTRUST_DW

```sql
EXEC sp_UpdateCTRUST_DW_TABLES
```

### sp_UpdateDWUSER_DW

```sql
EXEC sp_UpdateDWUSER_DW_TABLES
```

### sp_UpdateLU_LTR

```sql
EXEC sp_UpdateLU_LTR_TABLE
```

### sp_InsertLU_CUSTOMER

```sql
EXEC [dbo].[sp_InsertLU_CUSTOMER]
```

### sp_InsertDbtr_Balances

```sql
EXEC dbo.sp_InsertDbtr_Balances
```

### sp_InsertDbtr_Clnt_Generl_Inf

```sql
EXEC dbo.sp_InsertDbtr_Clnt_Generl_Inf
```

### sp_InsertDbtr_Comaker_Inf

```sql
EXEC dbo.sp_InsertDbtr_Comaker_Inf
```

### sp_InsertDbtr_General_Inf

```sql
EXEC dbo.sp_InsertDbtr_General_Inf
```

### sp_InsertDbtr_Status

```sql
EXEC dbo.sp_InsertDbtr_Status
```

### sp_InsertDbtr_Status_3

```sql
EXEC dbo.sp_InsertDbtr_Status_3
```


---

## Script Tasks

_No Script tasks._

---

## Event Handlers

| Event | Task | Type |
|-------|------|------|
| OnError | LogError | Execute SQL Task |
| OnInformation | LogRowCount | Execute SQL Task |

---

## Tables Involved

_No tables detected._

---

## Procedures Involved

| Procedure |
|-----------|
| dbo.sp_InsertDbtr_Balances |
| dbo.sp_InsertDbtr_Clnt_Generl_Inf |
| dbo.sp_InsertDbtr_Comaker_Inf |
| dbo.sp_InsertDbtr_General_Inf |
| dbo.sp_InsertDbtr_Status |
| dbo.sp_InsertDbtr_Status_3 |
| sp_UpdateCTRUST_DW_TABLES |
| sp_UpdateDWUSER_DW_TABLES |
| sp_UpdateLU_LTR_TABLE |

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
