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

The DW_Daily_Extraction package orchestrates the nightly refresh of the data warehouse by pulling flat‑file extracts from several source systems, validating their presence and integrity, and then loading the cleansed data into temporary staging tables. After the files are confirmed to be in the expected locations, the package reads the contents of files such as account payable, audit, contract, trust, daily payment, debtor balances, contact codes, and electronic payment records. Each data flow performs necessary transformations—removing unwanted characters, standardizing formats, and reconciling lookup values—to prepare the information for insertion into the warehouse. The cleaned rows are staged in a set of temporary tables that mirror the target schema, and any records that fail validation are routed to error files for further review. Once staging is complete, the package invokes a series of stored procedures that apply audit updates, promise‑related changes, and fact‑table inserts, thereby moving the data from staging into the final fact and dimension tables. Throughout the run, the package tracks success and failure conditions, triggers email notifications when issues arise, and archives the processed source files to preserve an audit trail. This end‑to‑end flow ensures that the warehouse reflects the latest daily transactional activity while maintaining data quality and providing mechanisms for error handling and communication.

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
| Dbtr_Balances | ManagedComponentHost | SELECT A.ACCOUNT_NUM, A.ACCOUNT_BALANCE, A.ACCT_BAL_CLIENT, A.AGENCY_BALANCE, A.AMT_PAID_ON_ACCT, A. |
| TMP_Dbtr_Balances | OLEDBDestination | [dbo].[TMP_Dbtr_Balances] |

### Dbtr_Cint_General_Inf

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_CInt_General_Inf | ManagedComponentHost | SELECT A.Client, LEFT(A.AcctNUM_From_Client,1)||RIGHT(A.AcctNUM_From_Client,4) as AcctNUM_From_Clien |
| TMP_Dbtr_Clnt_Generl_Inf | OLEDBDestination | [dbo].[TMP_Dbtr_Clnt_Generl_Inf] |

### Dbtr_Comaker_Inf

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_Comaker_Inf | ManagedComponentHost | SELECT A.ACCOUNT_NUM1 AS DBACCT, A.BAR_CODE_CHECK AS DCBCCK, A.CARRIER_ROUTE AS DCCART, SUBSTRING(A. |
| TMP_Dbtr_Comaker_Inf | OLEDBDestination | [dbo].[TMP_Dbtr_Comaker_Inf] |

### Dbtr_General_Inf

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_General_Inf | ManagedComponentHost | SELECT A.ACCOUNT_NUM1, SUBSTRING(A.LAST_NAME, 1, 20) AS DBLAST, SUBSTRING(A.FIRST_NAME, 1, 15) AS DB |
| Error_Hnd | FlatFileDestination |  |
| TMP_Dbtr_General_Inf | OLEDBDestination | [dbo].[TMP_Dbtr_General_Inf] |

### Dbtr_Status

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Dbtr_Status | ManagedComponentHost | SELECT A.ACCOUNT_NUM, A.LAST_ACTION_RESPONSE, A.AMOUNT_CANCELED, A.Asgn_To_Collected_ID, A.BAD_ADDR_ |
| TMP_Dbtr_Status | OLEDBDestination | [dbo].[TMP_Dbtr_Status] |

### Dbtr_Status3

| Component | Type | Detail |
|-----------|------|--------|
| Dbtr_Status3 | ManagedComponentHost | SELECT A.ACCOUNT_NUM1, A.LST_BTCH_TACT, A.LST_BTCH_TACT_DT, A.LST_EVNT_TACT, A.LST_EVNT_TACT_DT, sub |
| TMP_Dbtr_Status_3 | OLEDBDestination | [dbo].[TMP_Dbtr_Status_3] |

### ElectronicPay_Debtor

| Component | Type | Detail |
|-----------|------|--------|
| Data Conversion | DataConvert |  |
| Data Conversion 1 | DataConvert |  |
| ElectronicPay_Debtor | OLEDBDestination | [dbo].[ElectronicPay_Debtor] |
| ElectronicPay_Debtor_Error | OLEDBDestination | [dbo].[ElectronicPay_Debtor_Error] |
| Electronic_Pay_Debtor | ManagedComponentHost | SELECT ACCOUNT_NUM, Pending_E_Pmt_Index, Promised_Amount, Courtesy_Fee, Due_Date, Payment_Type, Bank |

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

The script begins by retrieving several runtime values that define source and destination locations, a replay flag, a day offset, and mail server details. It first verifies that the primary source folder is accessible; if not, it attempts to map the folder via a network command, sends a detailed email notification, and then checks an alternate source path. Depending on the outcome, it sends either a failure or fallback email and sets a flag indicating whether files were found.  

Next, the script ensures that the target queue and archive directory structures exist, creating any missing sub‑folders. It then attempts to move a predefined set of flat files from a fixed network location into the queue folder, recording each move or noting missing files in a message buffer. Any exceptions during this phase are captured, the error is appended to the buffer, and a success flag is cleared.  

After the initial move, the script sends an email summarizing the file‑transfer results. If the buffer indicates problems, it queries a database table that maps logical file names to physical locations (primary, archive, and alternate drives). Depending on whether replay mode is enabled, it either looks for files in a history folder based on the day offset or searches the primary location, then the archive folder, and finally alternate locations. Each located file is copied to the queue folder and the corresponding connection manager is updated.  

If any required file cannot be located, an email is sent with full diagnostic details, a log entry is written, and the task result is set to failure. Otherwise, when all expected files are successfully placed, the task completes with a success result. Helper methods are provided for sending email via SMTP and executing shell commands.

<details>
<summary>View Source Code</summary>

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
         * Example of writing to a variable:
         *  Dts.Variables["User::myStringVariable"].Value = "new value";
         * 
         * Example of reading from a package parameter:
         *  int batchId = (int) Dts.Variables["$Package::batchId"].Value;
         *  
         * Example of reading from a project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].Value;
         * 
         * Example of reading from a sensitive project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].GetSensitiveValue();
         * */

        #endregion

        #region Help:  Firing Integration Services events from a script
        /* This script task can fire events for logging purposes.
         * 
         * Example of firing an error event:
         *  Dts.Events.FireError(18, "Process Values", "Bad value", "", 0);
         * 
         * Example of firing an information event:
         *  Dts.Events.FireInformation(3, "Process Values", "Processing has started", "", 0, ref fireAgain)
         * 
         * Example of firing a warning event:
         *  Dts.Events.FireWarning(14, "Process Values", "No values received for input", "", 0);
         * */
        #endregion

        #region Help:  Using Integration Services connection managers in a script
        /* Some types of connection managers can be used in this script task.  See the topic 
         * "Working with Connection Managers Programatically" for details.
         * 
         * Example of using an ADO.Net connection manager:
         *  object rawConnection = Dts.Connections["Sales DB"].AcquireConnection(Dts.Transaction);
         *  SqlConnection myADONETConnection = (SqlConnection)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Sales DB"].ReleaseConnection(rawConnection);
         *
         * Example of using a File connection manager
         *  object rawConnection = Dts.Connections["Prices.zip"].AcquireConnection(Dts.Transaction);
         *  string filePath = (string)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Prices.zip"].ReleaseConnection(rawConnection);
         * */
        #endregion


        /// <summary>
        /// This method is called when this script task executes in the control flow.
        /// Before returning from this method, set the value of Dts.TaskResult to indicate success or failure.
        /// To open Help, press F1.
        /// </summary> 
        public void Main()
        {
            //System::TaskName,User::ArchiveFolder,User::bReplay,User::nDays,System::PackageName,User::QueueFolder,User::SourceFolder
            bool bReplay = (bool) Dts.Variables["User::bReplay"].Value; 
            int nDays = (int)Dts.Variables["User::nDays"].Value;
            string sourceFolder = Dts.Variables["User::SourceFolder"].Value.ToString();
            string sourceFolderAlt = Dts.Variables["User::SourceFolderAlt"].Value.ToString();
            string mailIP = Dts.Variables["User::mailIP"].Value.ToString();
            string queueFolder = Dts.Variables["User::QueueFolder"].Value.ToString();
            string archiveFolder = Dts.Variables["User::ArchiveFolder"].Value.ToString();
             
            // 1. confirm source is accessible 
            if (!Directory.Exists(sourceFolder))
            {
                // exec net use 
                string output = CmdExec("net use");
                string status = CmdExec("net use " + sourceFolder.Replace(@"\", string.Empty));

                // send an email 
                SendMail("DFW - Source Folder doesn't exist", 
                    sourceFolder +
                            " source folder is not accessible. Check files  accessibility. <br/><br/>Package: " + 
                            Dts.Variables["System::PackageName"].Value.ToString() + "; <br/><br/>Task: " + 
                            Dts.Variables["System::TaskName"].Value.ToString() + "; <br/><br/>net use (result): <br/>" + 
                            output.Replace("OK  ","<br/>OK  ") + 
                            "<br/>Retry: " + status, mailIP, MailPriority.High);

                // retry with alternative path 
                if (!Directory.Exists(sourceFolderAlt))
                {
                    SendMail("DFW - Alternative (UNC path) Source Folder is not accessible",
                    sourceFolderAlt +
                           " source (UNC path) folder is not accessible. Check files accessibility. <br/><br/>Package: " +
                           Dts.Variables["System::PackageName"].Value.ToString() + "; <br/><br/>Task: " +
                           Dts.Variables["System::TaskName"].Value.ToString() + "; <br/><br/>Alternative Path: " + sourceFolderAlt, mailIP, MailPriority.High);
                }
                else
                {
                    SendMail("DFW - Alternative (UNC path) Source Folder is used",
                    sourceFolderAlt +
                           " source (UNC path) folder is used due to shared folder inaccessibility.  <br/><br/>Package: " +
                           Dts.Variables["System::PackageName"].Value.ToString() + "; <br/><br/>Task: " +
                           Dts.Variables["System::TaskName"].Value.ToString() + "; <br/><br/>Alternative Path: " + sourceFolderAlt, mailIP, MailPriority.High); 
                }
                Dts.Variables["User::bFilesExist"].Value = false;
                return;
            }
             
            // 2. confirm destination queue and archive folders exist
            string[] aQueueFolder = queueFolder.Split(@"\".ToCharArray());
            StringBuilder sb = new StringBuilder();
            foreach (string a in aQueueFolder)
            {
                if (a == String.Empty)
                    continue;

                sb.Append(a);
                sb.Append(@"\");
                if (!Directory.Exists(sb.ToString()))
                {
                    Directory.CreateDirectory(sb.ToString());
                }
            }

            string[] aArchiveFolder = archiveFolder.Split(@"\".ToCharArray());
            sb = new StringBuilder();
            foreach (string a in aArchiveFolder)
            {
                if (a == String.Empty)
                    continue;

                sb.Append(a);
                sb.Append(@"\");
                if (!Directory.Exists(sb.ToString()))
                {
                    Directory.CreateDirectory(sb.ToString());
                }
            }

            bool bNoErrors = true;

            // MOVE FILES DIRECTLY FROM NORTHLAND AND SKIP THE REST OF THE CODE ON SUCCESS 
            StringBuilder sbMsg = new StringBuilder();
            try
            {
                // AUDIT.TXT
                if (File.Exists(@"\\msfacs\DW\AUDIT.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "AUDIT.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "AUDIT.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\AUDIT.TXT", queueFolder.Trim() + "AUDIT.TXT");
                        Dts.Connections["AUDIT.TXT"].ConnectionString = queueFolder.Trim() + "AUDIT.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\AUDIT.TXT); (Destination:" + Dts.Connections["AUDIT.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\AUDIT.TXT").AppendLine().Append("<br>");
                }

                // CTRUST.TXT
                if (File.Exists(@"\\msfacs\DW\CTRUST.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "CTRUST.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "CTRUST.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\CTRUST.TXT", queueFolder.Trim() + "CTRUST.TXT");
                        Dts.Connections["CTRUST.TXT"].ConnectionString = queueFolder.Trim() + "CTRUST.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\CTRUST.TXT); (Destination:" + Dts.Connections["CTRUST.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\CTRUST.TXT").AppendLine().Append("<br>");
                }

                // DWLET.TXT
                if (File.Exists(@"\\msfacs\DW\DWLET.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "DWLET.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "DWLET.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\DWLET.TXT", queueFolder.Trim() + "DWLET.TXT");
                        Dts.Connections["DWLET.TXT"].ConnectionString = queueFolder.Trim() + "DWLET.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\DWLET.TXT); (Destination:" + Dts.Connections["DWLET.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\DWLET.TXT").AppendLine().Append("<br>");
                }

                // DWUSER.TXT
                if (File.Exists(@"\\msfacs\DW\DWUSER.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "DWUSER.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "DWUSER.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\DWUSER.TXT", queueFolder.Trim() + "DWUSER.TXT");
                        Dts.Connections["DWUSER.TXT"].ConnectionString = queueFolder.Trim() + "DWUSER.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\DWUSER.TXT); (Destination:" + Dts.Connections["DWUSER.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\DWUSER.TXT").AppendLine().Append("<br>");
                }

                // ACCTPD.TXT
                if (File.Exists(@"\\msfacs\DW\ACCTPD.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "ACCTPD.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "ACCTPD.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\ACCTPD.TXT", queueFolder.Trim() + "ACCTPD.TXT");
                        Dts.Connections["ACCTPD.TXT"].ConnectionString = queueFolder.Trim() + "ACCTPD.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\ACCTPD.TXT); (Destination:" + Dts.Connections["ACCTPD.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\ACCTPD.TXT").AppendLine().Append("<br>");
                }

                // CONT.TXT
                if (File.Exists(@"\\msfacs\DW\CONT.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "CONT.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "CONT.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\CONT.TXT", queueFolder.Trim() + "CONT.TXT");
                        Dts.Connections["CONT.TXT"].ConnectionString = queueFolder.Trim() + "CONT.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\CONT.TXT); (Destination:" + Dts.Connections["CONT.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\CONT.TXT").AppendLine().Append("<br>");
                }

                // DAYPAY.TXT
                if (File.Exists(@"\\msfacs\DW\CallandDayPay\DAYPAY.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + @"CallandDayPay\DAYPAY.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + @"CallandDayPay\DAYPAY.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\CallandDayPay\DAYPAY.TXT", queueFolder.Trim() + @"DAYPAY.TXT");
                        Dts.Connections["DAYPAY.TXT"].ConnectionString = queueFolder.Trim() + @"DAYPAY.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\CallandDayPay\DAYPAY.TXT); (Destination:" + Dts.Connections["DAYPAY.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\CallandDayPay\DAYPAY.TXT").AppendLine().Append("<br>");
                }

                // DWCALL.TXT
                if (File.Exists(@"\\msfacs\DW\CallandDayPay\DWCALL.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + @"CallandDayPay\DWCALL.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + @"CallandDayPay\DWCALL.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\CallandDayPay\DWCALL.TXT", queueFolder.Trim() + @"DWCALL.TXT");
                        Dts.Connections["DWCALL.TXT"].ConnectionString = queueFolder.Trim() + @"DWCALL.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\CallandDayPay\DWCALL.TXT); (Destination:" + Dts.Connections["DWCALL.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\CallandDayPay\DWCALL.TXT").AppendLine().Append("<br>");
                }
            }
            catch (Exception ex)
            {
                sbMsg.Append(ex.Message).AppendLine().Append("<br>");
                bNoErrors = false;
            }

            SendMail("DFW - DW_Daily_Update file transfer results ",
                                                        sbMsg.ToString(),
                                                        mailIP, 
                                                        MailPriority.Normal);
            
            string fileLocation = String.Empty;

            if (sbMsg.Length > 0 && bNoErrors == false)
            {

                //bool bFilesExist = true;
                string sqlCmd = "SELECT fl.FileName, " +
                @"md.DriveLocation + CASE WHEN fl.path IS NOT NULL THEN '\' + fl.path ELSE '' END DriveLocation, " +
                @"md.DriveLetter, " +
                @"md.Alias + CASE WHEN fl.path IS NOT NULL THEN '\' + fl.path ELSE '' END Alias, " +
                @"fl.path, " +
                @"md.DriveLetter + ':\' + CASE WHEN fl.path IS NOT NULL THEN fl.path + '\' ELSE '' END + fl.FileName file_location, " +
                @"md_alt.DriveLocation + CASE WHEN fl.path IS NOT NULL THEN '\' + fl.path ELSE '' END  AltDriveLocation, " +
                @"md_alt.DriveLetter AltDriveLetter, " +
                @"md_alt.Alias + CASE WHEN fl.path IS NOT NULL THEN '\' + fl.path ELSE '' END AltAlias,  " +
                @"md_alt.DriveLetter + ':\' + CASE WHEN fl.path IS NOT NULL THEN fl.path + '\' ELSE '' END + CASE WHEN day(getdate()) > 9 THEN FORMAT(GETDATE(), 'M_dd_yyyy_DATA') ELSE FORMAT(GETDATE(), 'M_d_yyyy_DATA') + '\' END archive_folder, " +
                @"md_alt.DriveLetter + ':\' + CASE WHEN fl.path IS NOT NULL THEN fl.path + '\' ELSE '' END + CASE WHEN day(getdate()) > 9 THEN FORMAT(DATEADD(dd,-1,GETDATE()), 'M_dd_yyyy_DATA') ELSE FORMAT(DATEADD(dd,-1,GETDATE()), 'M_d_yyyy_DATA') + '\' END  archive_folder_history, " +
                @"CASE WHEN day(getdate()) > 9 THEN FORMAT(DATEADD(dd,0,GETDATE()), 'M_dd_yyyy_DATA') ELSE FORMAT(DATEADD(dd,0,GETDATE()), 'M_d_yyyy_DATA') + '\' END AltFolder, " +
                @"CASE WHEN day(getdate()) > 9 THEN FORMAT(DATEADD(dd,-1,GETDATE()), 'M_dd_yyyy_DATA') ELSE FORMAT(DATEADD(dd,-1,GETDATE()), 'M_d_yyyy_DATA') + '\' END AltFolderHistory " +
                "FROM [ETLFileLookup] fl JOIN ETLMappedDrive md on md.KeyETLMappedDrive = fl.KeyETLMappedDrive JOIN ETLMappedDrive md_alt on md_alt.KeyETLMappedDrive = fl.KeyETLMappedDriveAlt";

                object mstrConn = Dts.Connections["DW_MSTR_DM"].AcquireConnection(Dts.Transaction);
                using (SqlConnection masterConn = mstrConn as SqlConnection)
                {
                    using (SqlCommand masterCmd = new SqlCommand(sqlCmd, masterConn))
                    {
                        SqlDataReader reader = masterCmd.ExecuteReader();
                        while (reader.Read())
                        {
                            if (bReplay == true)
                            {
                                // the files need to be pulled from history folder 
                                // use nDays 
                                if (Directory.Exists(reader["AltDriveLocation"].ToString() + @"\" + DateTime.Today.AddDays(nDays).ToString("M_d_yyyy", null) + "_DATA"))
                                {
                                    // copy file 
                                    File.Copy(reader["AltDriveLocation"].ToString() + @"\" + DateTime.Today.AddDays(nDays).ToString("M_d_yyyy", null) + "_DATA" + @"\" + reader["fileName"].ToString().Trim(),
                                        queueFolder.Trim() + reader["fileName"].ToString().Trim(),
                                        true);
                                    Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                }
                                else
                                {
                                    Dts.Variables["User::bFilesExist"].Value = false;
                                    SendMail("DFW - " + reader["fileName"] + " is not found - (ON REPLAY) ",
                                                        reader["fileName"] + " is not found (REPLAY MODE); " +
                                                        "<br> Source Folder: " + sourceFolder +
                                                        "<br> Source Folder Alternative: " + sourceFolderAlt +
                                                        "<br> Queue Folder: " + queueFolder +
                                                        "<br> Archive Folder: " + archiveFolder +
                                                        "<br> ---------------------------------------------</br>" +
                                                        "<br> File Name: " + reader["fileName"].ToString() +
                                                        "<br> File Location: " + reader["file_location"].ToString() +
                                                        "<br> Alternative Drive Location: " + reader["AltDriveLocation"].ToString() +
                                                        "<br> Archive Folder: " + reader["archive_folder"].ToString() +
                                                        "<br> Archive Folder History: " + reader["archive_folder_history"].ToString() +
                                                        "<br> Alternative Folder: " + reader["AltFolder"].ToString() +
                                                        "<br> Alternative Folder History: " + reader["AltFolderHistory"].ToString(),
                                                        mailIP, 
                                                        MailPriority.High);

                                    Dts.Log(reader["fileName"] + " is not found", -1, null);
                                    Dts.TaskResult = (int)ScriptResults.Failure;
                                    return;
                                }
                            }
                            else
                            {
                                // check prime location 
                                fileLocation = reader["file_location"].ToString().Trim();
                                if (File.Exists(fileLocation))
                                {
                                    // copy to queue folder and set file location to queue 
                                    File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                        true);
                                    Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                }
                                else
                                {
                                    // check archive location 
                                    fileLocation = reader["archive_folder"].ToString().Trim() + @"\" + reader["fileName"].ToString().Trim();
                                    if (File.Exists(fileLocation))
                                    {
                                        // copy to queue folder and set file location to queue 
                                        File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                            true);
                                        Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                    }
                                    else
                                    {
                                        // check archive history 
                                        fileLocation = reader["archive_folder_history"].ToString().Trim() + @"\" + reader["fileName"].ToString().Trim();
                                        if (File.Exists(fileLocation))
                                        {
                                            // copy to queue folder and set file location to queue 
                                            File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                                true);
                                            Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                        }
                                        else
                                        {
                                            // check archive history 
                                            fileLocation = reader["AltDriveLocation"].ToString() + @"\" + reader["AltFolder"].ToString().Trim() + @"\" + reader["fileName"].ToString().Trim();
                                            if (File.Exists(fileLocation))
                                            {
                                                // copy to queue folder and set file location to queue 
                                                File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                                    true);
                                                Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                            }
                                            else
                                            {
                                                // check archive history 
                                                fileLocation = reader["AltDriveLocation"].ToString() +  @"\" + reader["AltFolderHistory"].ToString().Trim() + @"\" + reader["fileName"].ToString().Trim();
                                                if (File.Exists(fileLocation))
                                                {
                                                    // copy to queue folder and set file location to queue 
                                                    File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                                        true);
                                                    Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                                }
                                                else
                                                {
                                                    Dts.Variables["User::bFilesExist"].Value = false;
                                                    SendMail("DFW - " + reader["fileName"] + " is not found",
                                                        reader["fileName"] + " is not found; " +
                                                        "<br> Source Folder: " + sourceFolder +
                                                        "<br> Source Folder Alternative: " + sourceFolderAlt +
                                                        "<br> Queue Folder: " + queueFolder +
                                                        "<br> Archive Folder: " + archiveFolder +
                                                        "<br> ---------------------------------------------</br>" +
                                                        "<br> File Name: " + reader["fileName"].ToString() +
                                                        "<br> File Location: " + reader["file_location"].ToString() +
                                                        "<br> Alternative Drive Location: " + reader["AltDriveLocation"].ToString() +
                                                        "<br> Archive Folder: " + reader["archive_folder"].ToString() +
                                                        "<br> Archive Folder History: " + reader["archive_folder_history"].ToString() +
                                                        "<br> Alternative Folder: " + reader["AltFolder"].ToString() +
                                                        "<br> Alternative Folder History: " + reader["AltFolderHistory"].ToString(),
                                                        mailIP, 
                                                        MailPriority.High);
                                                    Dts.Log(reader["fileName"] + " is not found", -1, null);
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                        }
                        masterConn.Close();
                        Dts.Connections["DW_MSTR_DM"].ReleaseConnection(mstrConn);
                    }
                }
            }

            if (string.Compare(Dts.Variables["User::bFilesExist"].Value.ToString(), "true", true) == 0)
                Dts.TaskResult = (int)ScriptResults.Success;
            else 
                Dts.TaskResult = (int)ScriptResults.Failure;
		}

        private void SendMail(string subject, string body, string smtpClient, MailPriority priority)
        {
            MailMessage mail = new MailMessage();
            SmtpClient SmtpServer = new SmtpClient(smtpClient);

            mail.From = new MailAddress("dw@radiusgs.com");
            mail.To.Add("dw@radiusgs.com");
            mail.Subject = subject;
            mail.Body = body;
            mail.IsBodyHtml = true;
            mail.Priority = priority;
            SmtpServer.Port = 25;
            SmtpServer.EnableSsl = false;

            SmtpServer.Send(mail);
        }

        private string CmdExec(string cmd)
        {
            string output = string.Empty;
            string error = string.Empty;
            ProcessStartInfo psi =
                    new ProcessStartInfo(@"cmd.exe");
            psi.Arguments = " /c " + cmd;
            psi.RedirectStandardOutput = true;
            psi.WindowStyle = ProcessWindowStyle.Hidden;
            psi.UseShellExecute = false;
            Process proc = Process.Start(psi); ////
            StreamReader myOutput = proc.StandardOutput;
            proc.WaitForExit(2000);
            if (proc.HasExited)
            {
                output = myOutput.ReadToEnd();
            }
            return output;
        }

        #region ScriptResults declaration
        /// <summary>
        /// This enum provides a convenient shorthand within the scope of this class for setting the
        /// result of the script.
        /// 
        /// This code was generated automatically.
        /// </summary>
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

	}
}
```

</details>

### Raise Error

The provided code is a template for a SQL Server Integration Services Script Task. It includes extensive commented regions that illustrate common ways to interact with the SSIS runtime from within a script. These sections show how to read and write package variables and parameters, how to fire informational, warning, and error events for logging, and how to acquire and use connection managers such as ADO.NET or file connections. The actual executable logic resides in the Main method, which simply sets the task result to a failure value, causing the script task to end with an error outcome. Consequently, when the package runs, this script task will always fail, triggering any precedence constraints or event handlers linked to its failure path. The surrounding comments serve as a reference guide for developers who wish to replace the placeholder failure logic with custom functionality, such as data transformations, file operations, or calls to external services, while leveraging the demonstrated patterns for variable handling, event firing, and connection management within the Script Task environment. The script does not perform any meaningful work beyond indicating failure.

<details>
<summary>View Source Code</summary>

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
         * Example of reading from a package parameter:
         *  int batchId = (int) Dts.Variables["$Package::batchId"].Value;
         *  
         * Example of reading from a project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].Value;
         * 
         * Example of reading from a sensitive project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].GetSensitiveValue();
         * */

        #endregion

        #region Help:  Firing Integration Services events from a script
        /* This script task can fire events for logging purposes.
         * 
         * Example of firing an error event:
         *  Dts.Events.FireError(18, "Process Values", "Bad value", "", 0);
         * 
         * Example of firing an information event:
         *  Dts.Events.FireInformation(3, "Process Values", "Processing has started", "", 0, ref fireAgain)
         * 
         * Example of firing a warning event:
         *  Dts.Events.FireWarning(14, "Process Values", "No values received for input", "", 0);
         * */
        #endregion

        #region Help:  Using Integration Services connection managers in a script
        /* Some types of connection managers can be used in this script task.  See the topic 
         * "Working with Connection Managers Programatically" for details.
         * 
         * Example of using an ADO.Net connection manager:
         *  object rawConnection = Dts.Connections["Sales DB"].AcquireConnection(Dts.Transaction);
         *  SqlConnection myADONETConnection = (SqlConnection)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Sales DB"].ReleaseConnection(rawConnection);
         *
         * Example of using a File connection manager
         *  object rawConnection = Dts.Connections["Prices.zip"].AcquireConnection(Dts.Transaction);
         *  string filePath = (string)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Prices.zip"].ReleaseConnection(rawConnection);
         * */
        #endregion


		/// <summary>
        /// This method is called when this script task executes in the control flow.
        /// Before returning from this method, set the value of Dts.TaskResult to indicate success or failure.
        /// To open Help, press F1.
        /// </summary>
		public void Main()
		{
			// raise error
			Dts.TaskResult = (int)ScriptResults.Failure;
		}

        #region ScriptResults declaration
        /// <summary>
        /// This enum provides a convenient shorthand within the scope of this class for setting the
        /// result of the script.
        /// 
        /// This code was generated automatically.
        /// </summary>
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

	}
}
```

</details>

### Archive Processed Files

**Variables Read:** User::ArchiveFolder,User::QueueFolder,User::SourceFolder

**Variables Written:** User::bFilesExist

The script begins by retrieving three folder paths that are supplied to the task through package variables: a source location where files arrive, a holding queue where they are temporarily placed, and an archive destination for long‑term storage. It then verifies that the queue and archive folders exist, creating any missing sub‑folders along the supplied paths to guarantee a valid directory structure.

Next, the script examines the queue folder for files. If more than one file is present, it creates a uniquely named sub‑folder within the archive directory using the current date and time (formatted as yyyyMMdd_hhmmss) to avoid overwriting previous batches. All files currently residing in the queue are then moved individually into the appropriate archive location—either the base archive folder when only a single file exists, or the newly created timestamped sub‑folder when multiple files are detected.

After the file transfer completes, the script signals successful execution to the SSIS runtime by setting the task result to Success. Should any step encounter an error, the exception would propagate upward, causing the task to fail and allowing the package to handle the error according to its configured event handlers or precedence constraints. Overall, the script provides a reliable mechanism for staging incoming files, consolidating them into dated archive buckets, and clearing the queue for subsequent processing.

<details>
<summary>View Source Code</summary>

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
         *  Dts.Variables["User::myStringVariable"].Value = "new value";
         * 
         * Example of reading from a package parameter:
         *  int batchId = (int) Dts.Variables["$Package::batchId"].Value;
         *  
         * Example of reading from a project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].Value;
         * 
         * Example of reading from a sensitive project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].GetSensitiveValue();
         * */

        #endregion

        #region Help:  Firing Integration Services events from a script
        /* This script task can fire events for logging purposes.
         * 
         * Example of firing an error event:
         *  Dts.Events.FireError(18, "Process Values", "Bad value", "", 0);
         * 
         * Example of firing an information event:
         *  Dts.Events.FireInformation(3, "Process Values", "Processing has started", "", 0, ref fireAgain)
         * 
         * Example of firing a warning event:
         *  Dts.Events.FireWarning(14, "Process Values", "No values received for input", "", 0);
         * */
        #endregion

        #region Help:  Using Integration Services connection managers in a script
        /* Some types of connection managers can be used in this script task.  See the topic 
         * "Working with Connection Managers Programatically" for details.
         * 
         * Example of using an ADO.Net connection manager:
         *  object rawConnection = Dts.Connections["Sales DB"].AcquireConnection(Dts.Transaction);
         *  SqlConnection myADONETConnection = (SqlConnection)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Sales DB"].ReleaseConnection(rawConnection);
         *
         * Example of using a File connection manager
         *  object rawConnection = Dts.Connections["Prices.zip"].AcquireConnection(Dts.Transaction);
         *  string filePath = (string)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Prices.zip"].ReleaseConnection(rawConnection);
         * */
        #endregion


        /// <summary>
        /// This method is called when this script task executes in the control flow.
        /// Before returning from this method, set the value of Dts.TaskResult to indicate success or failure.
        /// To open Help, press F1.
        /// </summary> 
        public void Main()
        {
            //User::ArchiveFolder,User::QueueFolder,User::SourceFolder
            string sourceFolder = Dts.Variables["User::SourceFolder"].Value.ToString();
            string queueFolder = Dts.Variables["User::QueueFolder"].Value.ToString();
            string archiveFolder = Dts.Variables["User::ArchiveFolder"].Value.ToString();

            // confirm destination queue and archive folders exist
            string[] aQueueFolder = queueFolder.Split(@"\".ToCharArray());
            StringBuilder sb = new StringBuilder();
            foreach (string a in aQueueFolder)
            {
                if (a == String.Empty)
                    continue;

                sb.Append(a);
                sb.Append(@"\");
                if (!Directory.Exists(sb.ToString()))
                {
                    Directory.CreateDirectory(sb.ToString());
                }
            }

            string[] aArchiveFolder = archiveFolder.Split(@"\".ToCharArray());
            sb = new StringBuilder();
            foreach (string a in aArchiveFolder)
            {
                if (a == String.Empty)
                    continue;
 
                sb.Append(a);
                sb.Append(@"\");
                if (!Directory.Exists(sb.ToString()))
                {
                    Directory.CreateDirectory(sb.ToString());
                }
            }

            // move all queue files into archive 
            string[] files = Directory.GetFiles(queueFolder);
            if (files.Length > 1)
            {
                // create archive folder with date time in the name
                String archive_name = DateTime.Now.ToString("yyyyMMdd_hhmmss");
                Directory.CreateDirectory(archiveFolder + @"\" + archive_name);
                archiveFolder = archiveFolder + @"\" + archive_name + @"\";
            }

            foreach (string file in files)
            {
                string[] aFile = file.Split(@"\".ToCharArray());
                File.Move(file, archiveFolder + aFile[aFile.Length - 1]);
            }

            Dts.TaskResult = (int)ScriptResults.Success;
		}

        #region ScriptResults declaration
        /// <summary>
        /// This enum provides a convenient shorthand within the scope of this class for setting the
        /// result of the script.
        /// 
        /// This code was generated automatically.
        /// </summary>
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

	}
}
```

</details>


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
