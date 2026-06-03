# DW_Daily_Load_Pymt_Facts

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | DW_Daily_Load_Pymt_Facts |
| Project | CallMiner |
| Created By | CORP\vladislav.pilipets |
| Created Date | 11/12/2019 7:13:31 PM |
| Last Modified Version | 15.0.1100.123 |

---

## Description

The DW_Daily_Load_Pymt_Facts package orchestrates the daily loading of payment‑related fact data into the data warehouse. It begins by marking the environment as a production deployment through a simple update to a setting table, ensuring downstream processes recognize the run as live. Following this, the package invokes a series of stored procedures that together extract source data from the staging and master databases, apply any necessary transformations, and load the results into the appropriate fact tables.  

First, the procedure that inserts promise facts pulls promise‑related records, cleanses and aggregates them, and populates the promise fact table. Next, a procedure updates the account PDA (accounts payable/receivable) table, adjusting balances or statuses based on the latest transactional data. Then, the payment fact procedure loads detailed payment transactions, performing any required cleansing, currency conversion, or key enrichment before inserting them into the payment fact store. Finally, a procedure captures the first payment for each account or contract, inserting those records into a dedicated first‑payment fact table.  

All data movement occurs via the configured ADO.NET and OLEDB connections to the DW_STAGING and DW_MSTR_DM databases; the package relies on the encapsulated logic of the stored procedures rather than explicit data flow components, resulting in a streamlined, procedure‑driven ETL process for daily payment fact loading.

---

## Variables

_No variables._

---

## Connections

| Name | Type | Connection String |
|------|------|------------------|
| DW_MSTR_DM | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{3D82 |
| DW_MSTR_DM OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| DW_STAGING | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{2999 |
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
    N1["Load Facts
Sequence Container"]
    N2["Sequence Container
Sequence Container"]
    N0 -->|"Success"| N1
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

### sp_InsertPROMISE_FACT

```sql
EXEC sp_InsertPROMISE_FACT
```

### sp_UpdateACCTPDA

```sql
EXEC sp_UpdateACCTPDA
```

### sp_InsertPAYMENT_FACT

```sql
EXEC sp_InsertPAYMENT_FACT
```

### usp_Insert_FIRST_PAYMENT

```sql
EXEC usp_Insert_FIRST_PAYMENT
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
| sp_InsertPAYMENT_FACT |
| sp_InsertPROMISE_FACT |
| sp_UpdateACCTPDA |
| usp_Insert_FIRST_PAYMENT |

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
