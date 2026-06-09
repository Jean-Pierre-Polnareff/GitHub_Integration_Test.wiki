# Cache_Staging_Customer

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | DW_Daily_Stage_Customer |
| Project | DWDailyUpdate |
| Created By | CORP\vladislav.pilipets |
| Created Date | 11/8/2019 12:21:37 AM |
| Last Modified Version | 15.0.1100.123 |

---

## Description

The Cache_Staging_Customer package prepares the environment for a production run by updating a deployment flag to indicate that the package is executing in a production context. It then invokes a stored procedure that manages the lookup or insertion of customer dimension records, ensuring that the customer master data is current and consistent. Following this, the package executes a series of additional stored procedures within a staging container that handle the extraction, transformation, and loading of debtor‑related information. These procedures pull source data from the staging database, apply any necessary business‑rule transformations—such as formatting, validation, and aggregation—and load the results into the corresponding tables of the data mart database. The data covered includes debtor balances, general client information, comaker details, and various status attributes, all of which are refreshed to support downstream reporting and analytics. No flat files are involved; the entire process relies on database‑to‑database transfers orchestrated through the defined ADO.NET and OLE DB connections. The overall purpose of the package is to keep the customer and debtor staging caches synchronized with the latest source data, enabling reliable downstream processing.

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
    N0["DW_Setting to Production"]
    N1["sp_InsertLU_CUSTOMER"]
    subgraph N2["Staging Container"]
        N3["sp_InsertDbtr_Balances"]
        N4["sp_InsertDbtr_Clnt_Generl_Inf"]
        N5["sp_InsertDbtr_Comaker_Inf"]
        N6["sp_InsertDbtr_General_Inf"]
        N7["sp_InsertDbtr_Status"]
        N8["sp_InsertDbtr_Status_3"]
    end
    N2 -->|"Success"| N1
    N0 -->|"Success"| N2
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

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
