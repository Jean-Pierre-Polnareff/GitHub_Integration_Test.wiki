# Cache_Extractions

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | DW_Daily_Extraction |
| Project | CallMiner |
| Created By | CORP\vladislav.pilipets |
| Created Date | 10/31/2019 8:58:12 PM |
| Last Modified Version | 15.0.1100.123 |

---

## Description

The Cache_Extractions package orchestrates the nightly retrieval of various flat‑file extracts from a shared queue folder and loads the information into a set of temporary staging tables within the data warehouse. It begins by clearing out the existing contents of those staging tables to ensure a clean slate for the incoming data. Subsequently, it reads each source file—covering account payables, audit logs, contract details, trust information, daily payment records, and call activity—through parallel data flow components. Within those flows, the package performs light transformations such as formatting dates, trimming whitespace, and mapping file columns to the appropriate destination fields. The transformed rows are then inserted into the corresponding staging tables, which hold debtor balances, general debtor information, contact codes, comaker details, status history, and electronic payment debtor records, as well as error captures for audit discrepancies. Once all files have been processed and the staging tables populated, the package completes, leaving the data ready for downstream transformation or aggregation steps that will move it into the final dimensional model. This routine ensures that the warehouse consistently reflects the latest operational extracts from the source system.

---

## Variables

| Variable | Value |
|----------|-------|
| ArchiveFolder | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Archive\ |
| bFilesExist | -1 |
| bReplay | -1 |
| Incoming_Contact_Codes | 0 |
| Incoming_Day_Pay | 0 |
| Incoming_DW_Call | 0 |
| mailIP | 10.99.14.12 |
| nDay | -50 |
| nDays | -55 |
| QueueFolder | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\  |
| SourceFolder | O: |
| SourceFolderAlt | \\msfacs\DW |
| Variable | 0 |

---

## Connections

| Name | Type | Connection String |
|------|------|------------------|
| ACCTPD.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\ACCTPD.TXT |
| AUDIT.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\AUDIT.TXT |
| Audit_Error | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Error\Audit_Error.txt |
| CONT.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\CONT.TXT |
| CTRUST.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\CTRUST.TXT |
| DAYPAY.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DAYPAY.TXT |
| DEF CACHE | ADO.NET | server=msfacs;uid=ETL;Dsn=CacheDEF;port=1972;database=DEF;authentication method=0;static cursors=0;query timeout=1;unico |
| DWCALL.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWCALL.TXT |
| DWLET.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWLET.TXT |
| DWUSER.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWUSER.TXT |
| DW_RETENTION | ADO.NET | Data Source=DFW2-BISQL-001;Initial Catalog=DW_STAGING;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{223A |
| DW_RETENTION OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| ElectronicPay_Debtor_Error | Flat File | S:\LOG\ElectronicWebpayor_errors.csv |

---

## File Sources

| File | Path |
|------|------|
| ACCTPD.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\ACCTPD.TXT |
| AUDIT.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\AUDIT.TXT |
| Audit_Error | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Error\Audit_Error.txt |
| CONT.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\CONT.TXT |
| CTRUST.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\CTRUST.TXT |
| DAYPAY.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DAYPAY.TXT |
| DWCALL.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWCALL.TXT |
| DWLET.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWLET.TXT |
| DWUSER.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWUSER.TXT |
| ElectronicPay_Debtor_Error | S:\LOG\ElectronicWebpayor_errors.csv |

---

## Control Flow

```mermaid
flowchart TD
    N0["EXTRACTION
Sequence Container"]
    N1["Truncate Temp
Execute SQL Task"]
    N1 -->|"Success"| N0
```

---

## Data Flow

### Contact_Codes

| Component | Type | Detail |
|-----------|------|--------|
| Contact_Code | OLEDBDestination | [dbo].[Contact_Code] |
| Data Conversion | DataConvert |  |
| DEF_Contact_Codes | OLEDBSource | select * from [DEF]..[SQLUser].[Contact_Codes] |
| Row Count | RowCount |  |

### Dbtr_Balances

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_Balances | ManagedComponentHost | SELECT A.ACCOUNT_NUM,
A.ACCOUNT_BALANCE,
A.ACCT_BAL_CLIENT,
A.AGENCY_BALANCE,
A.AMT_PAID_ON_ACCT,
A. |
| TMP_Dbtr_Balances | OLEDBDestination | [dbo].[TMP_Dbtr_Balances] |

### Dbtr_Cint_General_Inf

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_CInt_General_Inf | ManagedComponentHost | SELECT A.Client,
LEFT(A.AcctNUM_From_Client,1)||RIGHT(A.AcctNUM_From_Client,4) as AcctNUM_From_Clien |
| TMP_Dbtr_Clnt_Generl_Inf | OLEDBDestination | [dbo].[TMP_Dbtr_Clnt_Generl_Inf] |

### Dbtr_Comaker_Inf

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_Comaker_Inf | ManagedComponentHost | SELECT A.ACCOUNT_NUM1 AS DBACCT,
A.BAR_CODE_CHECK AS DCBCCK,
A.CARRIER_ROUTE AS DCCART,
SUBSTRING(A. |
| TMP_Dbtr_Comaker_Inf | OLEDBDestination | [dbo].[TMP_Dbtr_Comaker_Inf] |

### Dbtr_General_Inf

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_General_Inf | ManagedComponentHost | SELECT A.ACCOUNT_NUM1,
SUBSTRING(A.LAST_NAME, 1, 20) AS DBLAST,
SUBSTRING(A.FIRST_NAME, 1, 15) AS DB |
| TMP_Dbtr_General_Inf | OLEDBDestination | [dbo].[TMP_Dbtr_General_Inf] |

### Dbtr_Status

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_Status | ManagedComponentHost | SELECT A.ACCOUNT_NUM,
A.LAST_ACTION_RESPONSE,
A.AMOUNT_CANCELED,
A.Asgn_To_Collected_ID,
A.BAD_ADDR_ |
| TMP_Dbtr_Status | OLEDBDestination | [dbo].[TMP_Dbtr_Status] |

### Dbtr_Status3

| Component | Type | Detail |
|-----------|------|--------|
| Dbtr_Status3 | ManagedComponentHost | SELECT A.ACCOUNT_NUM1,
A.LST_BTCH_TACT,
A.LST_BTCH_TACT_DT,
A.LST_EVNT_TACT,
A.LST_EVNT_TACT_DT,
sub |
| TMP_Dbtr_Status_3 | OLEDBDestination | [dbo].[TMP_Dbtr_Status_3] |

### ElectronicPay_Debtor

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Data Conversion 1 | DataConvert |  |
| ElectronicPay_Debtor | OLEDBDestination | [dbo].[ElectronicPay_Debtor] |
| ElectronicPay_Debtor_Error | OLEDBDestination | [dbo].[ElectronicPay_Debtor_Error] |
| Electronic_Pay_Debtor | ManagedComponentHost | SELECT ACCOUNT_NUM,
Pending_E_Pmt_Index,
Promised_Amount,
Courtesy_Fee,
Due_Date,
Payment_Type,
Bank |


---

## Execute SQL Tasks

### Truncate Temp

```sql
--CACHE DATA 
TRUNCATE TABLE Contact_Code 
TRUNCATE TABLE TMP_Dbtr_General_Inf 
TRUNCATE TABLE TMP_Dbtr_Status_3
TRUNCATE TABLE TMP_Dbtr_Status
TRUNCATE TABLE TMP_Dbtr_Clnt_Generl_Inf
TRUNCATE TABLE TMP_Dbtr_Balances
TRUNCATE TABLE TMP_Dbtr_Comaker_Inf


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

| Table | Operation |
|-------|-----------|
| Contact_Code | TRUNCATE |
| TMP_Dbtr_Balances | TRUNCATE |
| TMP_Dbtr_Clnt_Generl_Inf | TRUNCATE |
| TMP_Dbtr_Comaker_Inf | TRUNCATE |
| TMP_Dbtr_General_Inf | TRUNCATE |
| TMP_Dbtr_Status | TRUNCATE |
| TMP_Dbtr_Status_3 | TRUNCATE |
| dbo.Contact_Code | INSERT |
| dbo.ElectronicPay_Debtor | INSERT |
| dbo.ElectronicPay_Debtor_Error | INSERT |
| dbo.TMP_Dbtr_Balances | INSERT |
| dbo.TMP_Dbtr_Clnt_Generl_Inf | INSERT |
| dbo.TMP_Dbtr_Comaker_Inf | INSERT |
| dbo.TMP_Dbtr_General_Inf | INSERT |
| dbo.TMP_Dbtr_Status | INSERT |
| dbo.TMP_Dbtr_Status_3 | INSERT |

---

## Procedures Involved

_No procedures called._

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
