# DW_Daily_Load_Dim_Fact

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | DW_Daily_Load_Dim_Fact |
| Project | CallMiner |
| Created By | CORP\vladislav.pilipets |
| Created Date | 11/12/2019 7:13:31 PM |
| Last Modified Version | 15.0.1100.123 |

---

## Description

This SSIS package orchestrates a daily load routine for dimension and fact tables in the data warehouse. It begins by toggling a deployment‑mode indicator to a non‑production state, ensuring that any subsequent steps run in a safe environment. Within a sequence container, the package invokes a series of stored procedures that collectively move data from the staging area into the warehouse. First, a procedure captures the initial remote procedure call for each customer, preparing a snapshot of first‑time interactions. Next, another procedure updates the customer dimension, incorporating any new or changed attribute information derived from the staging tables. Finally, a procedure loads the call‑history fact table, inserting records that reflect the most recent call activity while preserving historical trends. After these data‑movement steps complete successfully, the package flips the deployment‑mode indicator back to production, signalling that the warehouse now holds the refreshed data ready for reporting and analysis. Throughout the run, no explicit data‑flow components are used; the workload is encapsulated entirely in the procedural logic executed against the target databases. This approach provides a straightforward, repeatable mechanism for keeping the dimensional model and associated fact data current on a daily basis.

---

## Variables

_No variables._

---

## Connections

| Name | Type | Connection String |
|------|------|------------------|
| DW_MSTR_DM | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{4AF7 |
| DW_MSTR_DM OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| DW_STAGING | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{BADF |
| DW_STAGING OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |

---

## File Sources

_No file sources._

---

## Control Flow

```mermaid
flowchart TD
    N0["DW_Setting to NON-Production
Execute SQL Task"]
    N1["DW_Setting to Production
Execute SQL Task"]
    N2["Sequence Container
Sequence Container"]
    N1 -->|"Success"| N2
    N2 -->|"Success"| N0
```

---

## Data Flow

_No data flow tasks._

---

## Execute SQL Tasks

### DW_Setting to NON-Production

```sql
UPDATE DW_SETTING SET DW_SETTING_VALUE = 0 WHERE DW_SETTING_NAME = 'IsProductionDeployment'
```

### DW_Setting to Production

```sql
UPDATE DW_SETTING SET DW_SETTING_VALUE = 1 WHERE DW_SETTING_NAME = 'IsProductionDeployment'
```

### Calls_ins_FirstRPCByCustomer

```sql
EXEC Calls_ins_FirstRPCByCustomer
```

### Dim_upd_LU_Customer

```sql
EXEC  Dim_upd_LU_Customer
```

### Fact_ins_Call_History_Fact

```sql
EXEC  Fact_ins_Call_History_Fact
```

### Fact_upd_Call_History_Fact

```sql
EXEC Fact_upd_Call_History_Fact
```

### usp_InsertActiveInventory

```sql
EXEC usp_InsertActiveInventory
```


---

## Script Tasks

_No Script tasks._

---

## Event Handlers

_No event handlers._

---

## Tables Involved

_No tables detected._

---

## Procedures Involved

| Procedure |
|-----------|
| Calls_ins_FirstRPCByCustomer |
| Dim_upd_LU_Customer |
| Fact_ins_Call_History_Fact |
| Fact_upd_Call_History_Fact |
| usp_InsertActiveInventory |

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
