# DW_Daily_Extraction

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | DW_Daily_Extraction |
| Project | CallMiner |
| Created By | CORP\vladislav.pilipets |
| Created Date | 10/31/2019 8:58:12 PM |
| Last Modified Version | 15.0.0900.40 |

---

## Description

The DW_Daily_Extraction package orchestrates a nightly process that pulls data from a series of flat‑file sources located in a shared queue folder and prepares it for insertion into the data warehouse. It begins by verifying that all expected files are present and accessible, then proceeds to extract the raw contents of each file. The extracted data undergoes a series of transformations that include cleaning unwanted characters, applying business rules, and enriching records with reference information from supporting tables. During transformation, any rows that fail validation are diverted to error flat files for later review, while the successfully processed rows are staged in temporary tables within the database. Once staging is complete, the package invokes a set of stored procedures that consolidate the staged data, apply audit‑driven updates, and populate fact tables such as the promise fact table. Throughout the run, the package monitors for errors, logs issues, and, if problems are detected, triggers a notification email to the operations team. Finally, it archives the processed source files and cleans up temporary work tables, leaving the warehouse refreshed with the day’s transactions and ready for downstream reporting.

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
| nDay | 0 |
| nDays | -5 |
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
| Audit_Error | Flat File | \\DFW2-BISQL-001\SSISFlatFileStage\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Error\Audit_Error.txt |
| CONT.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\CONT.TXT |
| CTRUST.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\CTRUST.TXT |
| DAYPAY.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DAYPAY.TXT |
| Dbtr_General_Inf_Error | Flat File | \\dfw2-bisql-001\SSISFlatFileStage\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Error\Dbtr_General_Inf_Error.txt |
| DEF CACHE | ADO.NET | server=msfacs;uid=ETL;Dsn=CacheDEF;port=1972;database=DEF;authentication method=0;static cursors=0;query timeout=1;unico |
| DWCALL.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWCALL.TXT |
| DWLET.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWLET.TXT |
| DWUSER.TXT | Flat File | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWUSER.TXT |
| DW_MSTR_DM | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{9B02 |
| DW_MSTR_DM OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| DW_STAGING | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{223A |
| DW_STAGING OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| ElectronicPay_Debtor_Error | Flat File | S:\LOG\ElectronicWebpayor_errors.csv |
| SMTP | SMTP | SmtpServer=10.99.14.12;UseWindowsAuthentication=False;EnableSsl=False; |
| Test_Dbtr_General_Inf | Flat File | \\dfw2-bisql-001\SSISFlatFileStage\000_oneoff\Test_Dbtr_General_Inf.csv |

---

## File Sources

| File | Path |
|------|------|
| ACCTPD.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\ACCTPD.TXT |
| AUDIT.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\AUDIT.TXT |
| Audit_Error | \\DFW2-BISQL-001\SSISFlatFileStage\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Error\Audit_Error.txt |
| CONT.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\CONT.TXT |
| CTRUST.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\CTRUST.TXT |
| DAYPAY.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DAYPAY.TXT |
| Dbtr_General_Inf_Error | \\dfw2-bisql-001\SSISFlatFileStage\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Error\Dbtr_General_Inf_Error.txt |
| DWCALL.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWCALL.TXT |
| DWLET.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWLET.TXT |
| DWUSER.TXT | S:\NIGHT JOBS FILE BACKUP\DW_Daily_Update\Queue\DWUSER.TXT |
| ElectronicPay_Debtor_Error | S:\LOG\ElectronicWebpayor_errors.csv |
| Test_Dbtr_General_Inf | \\dfw2-bisql-001\SSISFlatFileStage\000_oneoff\Test_Dbtr_General_Inf.csv |

---

## Control Flow

```mermaid
flowchart TD
    N0["EXTRACTION
Sequence Container"]
    N1["Initialize - Confirm File locations
Script Task"]
    N2["Raise Error
Script Task"]
    N3["Send Mail Task
Send Mail Task"]
    N4["Sequence Container
Sequence Container"]
    N5["Truncate Temp
Execute SQL Task"]
    N1 -->|"Success"| N5
    N5 -->|"Success"| N0
    N0 -->|"Success"| N4
    N1 -->|"Success"| N3
    N3 -->|"Success"| N2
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
| Error_Hnd | FlatFileDestination |  |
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

### ACCTPD

| Component | Type | Detail |
|-----------|------|--------|
| ACCTPD | FlatFileSource |  |
| Amount_Paid_Account | OLEDBDestination | [dbo].[Amount_Paid_Account] |
| Data Conversion | DataConvert |  |

### AUDIT

| Component | Type | Detail |
|-----------|------|--------|
| AUDIT | FlatFileSource |  |
| Audit | OLEDBDestination | [dbo].[AUDIT] |
| Audit_Error | FlatFileDestination |  |
| Data Conversion | DataConvert |  |
| Date Time | DerivedColumn |  |

### CONT

| Component | Type | Detail |
|-----------|------|--------|
| CONT | FlatFileSource |  |
| Contact_Code_History | OLEDBDestination | [dbo].[Contact_Code_History] |
| Data Conversion | DataConvert |  |

### CTRUST

| Component | Type | Detail |
|-----------|------|--------|
| CTRUST | FlatFileSource |  |
| CTrust | OLEDBDestination | [dbo].[CTRUST] |

### DAYPAY

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| DayPay | OLEDBDestination | [dbo].[daypay] |
| DayPay_txt | FlatFileSource |  |

### DWCALL2

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| DwCall_txt | FlatFileSource |  |
| Row Count | RowCount |  |
| Tmp_CallHistory2 | OLEDBDestination | [dbo].[tmp_CallHistory2] |

### DWLET

| Component | Type | Detail |
|-----------|------|--------|
| DWLET | FlatFileSource |  |
| Letter | OLEDBDestination | [dbo].[Letter] |

### DWUSER

| Component | Type | Detail |
|-----------|------|--------|
| DWUSER | FlatFileSource |  |
| DW_User | OLEDBDestination | [dbo].[DW_User] |


---

## Execute SQL Tasks

### Data pre-validation fix

```sql
update a 
set orig_value = replace(orig_value,'"',''), 
	new_value = replace(new_value,'"','')
from DW_STAGING.dbo.Audit a 
where orig_value like '%"%' 
	or new_value like '%"%'
```

### sp_applyauditupdates

```sql
EXEC sp_ApplyAuditUpdates
```

### sp_ApplyAudit_PROMISES

```sql
EXEC sp_ApplyAudit_PROMISES
```

### sp_InsertPROMISE_FACT

```sql
EXEC sp_InsertPROMISE_FACT
```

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

-- FILE DATA 
TRUNCATE TABLE CTrust
TRUNCATE TABLE DW_User
TRUNCATE TABLE Letter 
TRUNCATE TABLE [Audit] 
TRUNCATE TABLE Tmp_CallHistory2 

-- DELETE CACHE DATA FOR CURRENT LOAD 
DELETE d 
FROM daypay d 
WHERE cast(importdate as date) = cast(getdate() as date) 

DELETE 
FROM Amount_paid_account 
WHERE CAST(importdate AS DATE) = CAST(GETDATE() AS DATE) 

DELETE 
FROM Contact_Code_History 
WHERE CAST(importdate AS DATE) = CAST(GETDATE() AS DATE) 

```


---

## Script Tasks

### Initialize - Confirm File locations

**Variables Read:** System::TaskName,User::ArchiveFolder,User::bReplay,User::mailIP,User::nDays,System::PackageName,User::QueueFolder,User::SourceFolder,User::SourceFolderAlt

**Variables Written:** User::bFilesExist

The script begins by verifying access to a designated source folder. If inaccessible, it attempts to use an alternative source path, sends email notifications regarding accessibility issues, and flags that no files are available for processing. If the source folder is accessible, it ensures the destination folders for queuing and archiving exist, creating them if necessary. The script then attempts to move a specific set of files from a fixed network location to the queue folder, checking each file's existence in source and destination, moving files when needed, and logging actions. After processing these files, it sends a summary email detailing the move results. If errors occurred during the file moves or the initial source check failed, the script proceeds to locate and copy files based on database records. It checks multiple potential locations (primary, archive, and alternative drives) for each file, copying the first available copy to the queue folder. In replay mode, it uses a history folder determined by a specified number of days to locate files. During this process, if any file cannot be found in the expected locations, the script sends an error email, logs the failure, and marks the task as failed. Finally, the task result is set to success if all required files were successfully processed or copied, otherwise to failure. Helper methods for sending emails and executing command-line operations support these functions.

```csharp
#region Help:  Introduction to the script task
/* The Script Task allows you to perform virtually any operation that can be accomplished in
 * a .Net application within the context of an Integration Services control flow. 
 * 
 * Expand the other regions which have "Help" prefixes for examples of specific ways to use
 * Integration Services features within this script task. */
#endregion


#region Namespaces
using System;
using System.Data;
using System.Data.SqlClient;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Net.Mail;
using System.Diagnostics; 
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms; 
#endregion

namespace ST_5514d1d31e7a4155a4df3ffc3296573b
{
    /// <summary>
    /// ScriptMain is the entry point class of the script.  Do not change the name, attributes,
    /// or parent of this class.
    /// </summary>
	[Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
	public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
	{
        #region Help:  Using Integration Services variables and parameters in a script
        /* To use a variable in this script, first ensure that the variable has been added to 
         * either the list contained in the ReadOnlyVariables property or the list contained in 
         * the ReadWriteVariables property of this script task, according to whether or not your
         * code needs to write to the variable.  To add the variable, save this script, close this instance of
         * Visual Studio, and update the ReadOnlyVariables and 
         * ReadWriteVariables properties in the Script Transformation Editor window.
         * To use a parameter in this script, follow the same steps. Parameters are always read-only.
         * 
         * Example of reading from a variable:
         *  DateTime startTime = (DateTime) Dts.Variables["System::StartTime"].Value;
         * 
         * Example of writing to
```

### Raise Error

The provided script is a minimal SSIS Script Task that serves as a template for custom .NET code execution within an Integration Services package. When the task runs, the Main method is invoked automatically by the SSIS runtime. Inside this method, the script immediately assigns a failure status to the Dts.TaskResult property by setting it to the integer value corresponding to the ScriptResults.Failure enumeration. This causes the script task to conclude with a failure outcome, which propagates to the package’s control flow and can trigger downstream precedence constraints, event handlers, or logging mechanisms based on how the package is configured. 

The surrounding regions contain extensive help comments that illustrate common patterns for interacting with SSIS features from within a script, such as reading and writing variables, firing events (information, warning, error), and acquiring and releasing connection managers. However, none of those examples are actually executed in this particular implementation; they are present solely for reference and guidance. Consequently, the script’s sole purpose is to demonstrate how to set the task result programmatically, and in its current form it will always cause the script task to fail upon execution. Any additional logic would need to be added to the Main method to perform meaningful work before determining success or failure.

```csharp
#region Help:  Introduction to the script task
/* The Script Task allows you to perform virtually any operation that can be accomplished in
 * a .Net application within the context of an Integration Services control flow. 
 * 
 * Expand the other regions which have "Help" prefixes for examples of specific ways to use
 * Integration Services features within this script task. */
#endregion


#region Namespaces
using System;
using System.Data;
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms;
#endregion

namespace ST_85a62a3c1a994e76adfce1e09dd23edd
{
    /// <summary>
    /// ScriptMain is the entry point class of the script.  Do not change the name, attributes,
    /// or parent of this class.
    /// </summary>
	[Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
	public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
	{
        #region Help:  Using Integration Services variables and parameters in a script
        /* To use a variable in this script, first ensure that the variable has been added to 
         * either the list contained in the ReadOnlyVariables property or the list contained in 
         * the ReadWriteVariables property of this script task, according to whether or not your
         * code needs to write to the variable.  To add the variable, save this script, close this instance of
         * Visual Studio, and update the ReadOnlyVariables and 
         * ReadWriteVariables properties in the Script Transformation Editor window.
         * To use a parameter in this script, follow the same steps. Parameters are always read-only.
         * 
         * Example of reading from a variable:
         *  DateTime startTime = (DateTime) Dts.Variables["System::StartTime"].Value;
         * 
         * Example of writing to a variable:
         *  Dts.Variables["User::myStringVariable"].Value = "new value";
         * 
         * Example of reading from a package paramet
```

### Archive Processed Files

**Variables Read:** User::ArchiveFolder,User::QueueFolder,User::SourceFolder

**Variables Written:** User::bFilesExist

The script begins by retrieving three folder paths that are supplied to the task through its configuration: a location where incoming files are initially placed, a staging area used as a queue, and a destination where processed files are stored for long‑term retention. It then ensures that the queue and archive folders exist by parsing each path into its constituent directories and creating any missing sub‑folders along the way.

Next, the script examines the queue folder for files. If more than one file is present, it creates a uniquely named sub‑folder inside the archive location using the current date and time (formatted as year‑month‑day_hour‑minute‑second) to avoid overwriting previous batches. The archive path is then updated to point to this newly created sub‑folder.

Each file found in the queue is moved individually to the archive folder, preserving the original file name while relocating the content from the staging area to the permanent store. After all queued files have been archived, the script signals successful completion to the hosting Integration Services package by setting the task result to success. If any step fails, an exception would propagate, causing the task to result in failure and allowing the package to handle the error according to its event handling logic. This script therefore provides a reliable mechanism for transferring files from a temporary queue to a dated archive, ensuring that required directory structures are in place before the move occurs.

```csharp
#region Help:  Introduction to the script task
/* The Script Task allows you to perform virtually any operation that can be accomplished in
 * a .Net application within the context of an Integration Services control flow. 
 * 
 * Expand the other regions which have "Help" prefixes for examples of specific ways to use
 * Integration Services features within this script task. */
#endregion


#region Namespaces
using System;
using System.Data;
using System.Data.SqlClient;
using System.Collections.Generic;
using System.IO;
using System.Text;
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms; 
#endregion

namespace ST_5514d1d31e7a4155a4df3ffc3296573b
{
    /// <summary>
    /// ScriptMain is the entry point class of the script.  Do not change the name, attributes,
    /// or parent of this class.
    /// </summary>
	[Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
	public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
	{
        #region Help:  Using Integration Services variables and parameters in a script
        /* To use a variable in this script, first ensure that the variable has been added to 
         * either the list contained in the ReadOnlyVariables property or the list contained in 
         * the ReadWriteVariables property of this script task, according to whether or not your
         * code needs to write to the variable.  To add the variable, save this script, close this instance of
         * Visual Studio, and update the ReadOnlyVariables and 
         * ReadWriteVariables properties in the Script Transformation Editor window.
         * To use a parameter in this script, follow the same steps. Parameters are always read-only.
         * 
         * Example of reading from a variable:
         *  DateTime startTime = (DateTime) Dts.Variables["System::StartTime"].Value;
         * 
         * Example of writing to a variable:
         *  Dts.Variables["User::mySt
```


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
| Audit | TRUNCATE |
| CTrust | TRUNCATE |
| Contact_Code | TRUNCATE |
| DW_STAGING.dbo.Audit | READ |
| DW_User | TRUNCATE |
| Letter | TRUNCATE |
| TMP_Dbtr_Balances | TRUNCATE |
| TMP_Dbtr_Clnt_Generl_Inf | TRUNCATE |
| TMP_Dbtr_Comaker_Inf | TRUNCATE |
| TMP_Dbtr_General_Inf | TRUNCATE |
| TMP_Dbtr_Status | TRUNCATE |
| TMP_Dbtr_Status_3 | TRUNCATE |
| Tmp_CallHistory2 | TRUNCATE |
| dbo.AUDIT | INSERT |
| dbo.Amount_Paid_Account | INSERT |
| dbo.CTRUST | INSERT |
| dbo.Contact_Code | INSERT |
| dbo.Contact_Code_History | INSERT |
| dbo.DW_User | INSERT |
| dbo.ElectronicPay_Debtor | INSERT |
| dbo.ElectronicPay_Debtor_Error | INSERT |
| dbo.Letter | INSERT |
| dbo.TMP_Dbtr_Balances | INSERT |
| dbo.TMP_Dbtr_Clnt_Generl_Inf | INSERT |
| dbo.TMP_Dbtr_Comaker_Inf | INSERT |
| dbo.TMP_Dbtr_General_Inf | INSERT |
| dbo.TMP_Dbtr_Status | INSERT |
| dbo.TMP_Dbtr_Status_3 | INSERT |
| dbo.daypay | INSERT |
| dbo.tmp_CallHistory2 | INSERT |

---

## Procedures Involved

| Procedure |
|-----------|
| sp_ApplyAuditUpdates |
| sp_ApplyAudit_PROMISES |
| sp_InsertPROMISE_FACT |

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
