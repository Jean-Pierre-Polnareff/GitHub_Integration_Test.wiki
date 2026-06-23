# PostDates

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | PostDates |
| Project | DWDailyUpdate |
| Created By | NORTHLAND\mle |
| Created Date | 6/27/2012 9:55:56 AM |
| Last Modified Version | 15.0.1100.123 |

---

## Description

The package begins by initializing the run environment and checking whether the job has already executed for the current day to avoid duplicate processing. It then locates the source CSV file containing post‑date information, copies the file to production and archive locations, and removes any files older than twelve hours to keep the workspace clean. The core data flow reads the CSV file, performs necessary cleansing and formatting, and stages the resulting rows in a staging table within the DW_Staging database. Once the data is staged, the package truncates the target production table in the DW_MSTR_DM database and loads the staged records into the customer post‑dates table. Following the load, several stored procedures are invoked to maintain historical snapshots, generate twelve‑month reporting tables, and update related history logs. Throughout the workflow, script tasks handle additional file‑system operations such as copying files to alternate drives and refreshing dependent reports. Finally, the package sends email notifications—success or failure messages—to appropriate stakeholders, ensuring that any issues are promptly communicated while confirming successful completion when all steps finish without error. This end‑to‑end process extracts post‑date data from a flat file, transforms it for consistency, and loads it into the data warehouse for downstream reporting and analysis.

---

## Variables

| Variable | Value |
|----------|-------|
| bFileCurrent | -1 |
| bFileExists | -1 |
| DaysDelinquent | 0 |
| EmailFileErrorTo | vladislav.pilipets@radiusgs.com |
| EmailFrom | dw@radiusgs.com |
| EmailTo | vladislav.pilipets@radiusgs.com |
| ErrorMessage |  |
| Process | PostDates |
| ProcessFolder | \\DFW2-BISQL-001\SSISPackagesProduction\ |
| ProcessJob | Post Dates Load |
| SourceFile | Collector_PostDates_Detail_dept.csv |
| SourceFolder | \\10.120.0.22\dw\PD\ |
| SourceFolderNorthland | P:\BusinessIntelligenceRpts\BAMPDC\Data\ |

---

## Connections

| Name | Type | Connection String |
|------|------|------------------|
| CSV FILE | Flat File | \\DFW2-BISQL-001\SSISPackagesProduction\Post Dates Load\PostDates\Collector_PostDates_Detail_dept.csv |
| DW_MSTR_DM | OLE DB | Data Source=DFW2-BISQL-001;Initial Catalog=DW_MSTR_DM;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| DW_Staging | OLE DB | Data Source=DFW2-BISQL-001;Initial Catalog=DW_Staging;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| SMTP | SMTP | SmtpServer=10.100.10.233;UseWindowsAuthentication=False;EnableSsl=False; |

---

## File Sources

| File | Path |
|------|------|
| CSV FILE | \\DFW2-BISQL-001\SSISPackagesProduction\Post Dates Load\PostDates\Collector_PostDates_Detail_dept.csv |

---

## Control Flow

```mermaid
flowchart TD
    N0["Copy to Production and Archive Group 2"]
    N1["Copy to Production Group 1"]
    N2("DF DW_Staging dfPostDates")
    N3["DW_MSTR_DM  usp_Insert_Tbl_Postdates_Snapshot"]
    N4["DW_MSTR_DM usp_InsertTblRptPostdate12Mth"]
    N5["Initilalize"]
    N6["Insert into DW_MSTR_DM TBL_Customer_PostDates"]
    N7["SCR Copy File to MNSQL5 I DRIVE"]
    N8["SCR Delete files older than 12 hours"]
    N9["SCR Refresh and Reports Group 1"]
    N10["SCR Refresh and Reports Group 2"]
    N11["SM Email failure"]
    N12["SM Email success"]
    N13["SM Email success PDC"]
    N14["SM Post Dates Load Failed"]
    N15["SM Watch File Failed"]
    N16["SQL Check If Job Ran Today"]
    N17["SQL DW_MSTR_DM  Execute sp_Insert_Postdates_Hist"]
    N18["SQL Truncate Production tbl_Customer_PostDates"]
    N19["TRUNCATE DW_Staging dfPostDates"]
    N19 -->|"Success"| N2
    N5 -->|"Success"| N15
    N2 -->|"Success"| N14
    N8 -->|"Success"| N12
    N1 -->|"Success"| N10
    N5 -->|"Success"| N11
    N10 -->|"Success"| N0
    N16 -->|"Success"| N5
    N5 -->|"Success"| N19
    N9 -->|"Success"| N1
    N2 -->|"Success"| N18
    N0 -->|"Success"| N7
    N4 -->|"Success"| N9
    N18 -->|"Success"| N6
    N7 -->|"Success"| N8
    N17 -->|"Success"| N3
    N3 -->|"Success"| N4
    N1 -->|"Success"| N13
    N6 -->|"Success"| N17
```

---

## Data Flow

### DF DW_Staging dfPostDates

| Component | Type | Detail |
|-----------|------|--------|
| DW_Staging dfPostDates | OLEDBDestination | [dbo].[dfPostDates] |
| Flat File Source | FlatFileSource | \\DFW2-BISQL-001\SSISPackagesProduction\Post Dates Load\PostDates\Collector_PostDates_Detail_dept.csv |


---

## Execute SQL Tasks

### DW_MSTR_DM  usp_Insert_Tbl_Postdates_Snapshot

```sql
EXEC dbo.usp_Insert_Tbl_PostDates_Snapshot
```

### DW_MSTR_DM usp_InsertTblRptPostdate12Mth

```sql
EXEC dbo.usp_InsertTblRptPostdate12Mth
```

### Insert into DW_MSTR_DM TBL_Customer_PostDates

```sql

INSERT INTO DW_MSTR_DM.dbo.TBL_Customer_PostDates
(  
   CUSTOMER_ID 
  ,PROMISE_PAY_DATE 
  ,PROMISE_PAYMENT 
  ,PAYMENT_TYPE 
  ,CLIENT_NUMBER 
  ,CLIENT_ID 
  ,NAME 
  ,LIST_DATE 
  ,IMPORT_DATE
  ,Coll_ID
)
SELECT DISTINCT 
 CAST(df.CUSTOMER_ID AS BIGINT) AS Customer_id
,CAST(df.PROMISE_PAY_DATE AS DATETIME) AS Promise_Pay_Date
,CAST(df.PROMISE_PAYMENT AS NUMERIC(18,2)) AS Promise_Payment
,CAST(df.PAYMENT_TYPE AS VARCHAR(50)) AS Payment_Type
,CAST(df.CLIENT_NUMBER AS VARCHAR(50)) AS Client_Number
,CAST(df.CLIENT_ID AS VARCHAR(50)) AS Client_Id
,CAST(df.NAME AS VARCHAR(100)) AS Name
,CAST(df.LIST_DATE AS VARCHAR(50)) AS List_Date
,GETDATE() AS IMPORT_DATE
,CAST(df.Coll_ID AS VARCHAR(10)) AS Coll_ID
FROM
DW_STAGING.dbo.dfPostDates df
```

### SQL Check If Job Ran Today

```sql
SELECT MIN(DATEDIFF(DAY,IMPORT_DATE,GETDATE())) AS DaysDelinquent FROM dw_mstr_dm.dbo.TBL_Customer_PostDates
```

### SQL DW_MSTR_DM  Execute sp_Insert_Postdates_Hist

```sql
EXEC sp_Insert_Postdates_Hist
```

### SQL Truncate Production tbl_Customer_PostDates

```sql
TRUNCATE TABLE dbo.tbl_Customer_PostDates
```

### TRUNCATE DW_Staging dfPostDates

```sql
TRUNCATE TABLE dbo.dfPostDates
```


---

## Script Tasks

### Copy to Production and Archive Group 2

ScriptAnalysis:
The script is an SSIS Script Task written in C# that automates the copying of Excel workbook files to several network locations while appending a timestamp to each copied file’s name. The entry point, Main, invokes a helper method three times, each call specifying a source Excel file and a target folder where the file should be placed. The helper method begins by generating a string that captures the current date and time in a format suitable for a file name suffix. It then extracts the base name of the source file, combines it with the timestamp, and re‑adds the original file extension to create a new file name that includes the timestamp. Using the .NET File.Copy method, the script attempts to copy the source file to the destination folder, supplying the newly constructed file name and indicating that an existing file with the same name should be overwritten. Any exceptions that arise during the copy operation are caught and silently ignored, allowing the process to continue without interruption. After all three copy attempts have been made, the script sets the task result to Success, signalling to the SSIS package that the script completed without error. Overall, the script provides a simple mechanism for versioned backup or distribution of specific Excel reports across multiple directories.

<details>
<summary>View Source Code</summary>

```csharp
/*
   Microsoft SQL Server Integration Services Script Task
   Write scripts using Microsoft Visual C# 2008.
   The ScriptMain is the entry point class of the script.
*/

using System;
using System.Data;
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms;
using System.IO;

namespace ST_f68ce6cc993e4bf29599517eb9de9391.csproj
{
    [Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
    public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
    {

        #region VSTA generated code
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion


        public void Main()
        {

            copyFile("\\\\MNSQL5\\excelreports\\BEAT\\BEAT_DASHBOARD.xlsm", "\\\\northland\\colmgr\\BusinessIntelligenceRpts\\Liquidation_Tracking_Tool\\");
            copyFile("\\\\MNSQL5\\excelreports\\BEAT\\BEAT_DASHBOARD.xlsm", "\\\\northland\\colmgr\\BusinessIntelligenceRpts\\Liquidation_Tracking_Tool\\History\\");
            copyFile("\\\\Mnsql5\\excelreports\\Collection_Summary.xlsm", "\\\\northland\\Colmgr\\BusinessIntelligenceRpts\\Payments\\");

            Dts.TaskResult = (int)ScriptResults.Success;

        }

        public void copyFile(string sourceFilePath, string productionFilePath)
        {
            //SET DATE FOR FILE TIMESTAMP
            string datetime = DateTime.Now.ToString("MMddyyyyHHmm");

            //SET FILE NAMES AND APPEND WITH DATE
            string destinationName = Path.GetFileNameWithoutExtension(sourceFilePath) + '_' + datetime + Path.GetExtension(sourceFilePath);

            //COPY FILES  
            try
            {
                File.Copy(sourceFilePath, productionFilePath + destinationName, true);
            }
            catch
            {

            }
        }

    }
}
```

</details>

### Copy to Production Group 1

This SSIS script task automates the duplication of two Excel workbook files from a source location to a destination folder, appending a timestamp to each copied file to create versioned backups. The Main method serves as the entry point, invoking a helper routine named copyFile twice—once for each workbook path—before signaling successful completion to the SSIS runtime. The copyFile method begins by generating a timestamp string based on the current system date and time, formatted as month, day, year, hour, and minute. It then extracts the base name and extension of the source file, concatenates the base name with an underscore and the timestamp, and re‑attaches the original extension to form a new filename that reflects the moment of copying. Using the constructed destination path, the method attempts to copy the source file to the target directory, overwriting any existing file with the same name if the overwrite flag is set. Any exceptions that occur during the copy operation are silently caught and ignored, allowing the task to proceed without interruption. After both files have been processed, the Main method sets the task result to Success, indicating that the script executed without error. Overall, the script provides a simple mechanism for timestamped file archiving within an SSIS package.

<details>
<summary>View Source Code</summary>

```csharp
/*
   Microsoft SQL Server Integration Services Script Task
   Write scripts using Microsoft Visual C# 2008.
   The ScriptMain is the entry point class of the script.
*/

using System;
using System.Data;
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms;
using System.IO;

namespace ST_f68ce6cc993e4bf29599517eb9de9391.csproj
{
    [Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
    public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
    {

        #region VSTA generated code
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion     

        public void Main()
        {

            copyFile("\\\\Mnsql5\\excelreports\\BAM\\BAMPDCBuster_Summary.xlsm", "\\\\northland\\Colmgr\\BusinessIntelligenceRpts\\BAMPDC\\");

            copyFile("\\\\Mnsql5\\excelreports\\BAM\\BAMPDCBuster.xlsm", "\\\\northland\\Colmgr\\BusinessIntelligenceRpts\\BAMPDC\\");
            
            Dts.TaskResult = (int)ScriptResults.Success;

        }

        public void copyFile(string sourceFilePath, string productionFilePath)
        {
            //SET DATE FOR FILE TIMESTAMP
            string datetime = DateTime.Now.ToString("MMddyyyyHHmm");

            //SET FILE NAMES AND APPEND WITH DATE
            string destinationName = Path.GetFileNameWithoutExtension(sourceFilePath) + '_' + datetime + Path.GetExtension(sourceFilePath);

            //COPY FILES  
            try
            {
                File.Copy(sourceFilePath, productionFilePath + destinationName, true);
            }
            catch
            {

            }
        }

    }
}
```

</details>

### Initilalize

**Variables Read:** User::Process,User::ProcessFolder,User::ProcessJob,User::SourceFile,User::SourceFolder,User::SourceFolderNorthland

**Variables Written:** User::bFileCurrent,User::bFileExists

The script task implements a timed polling mechanism that waits for a specific file to appear in one of two source locations. It reads several configuration values that define the file name, the folders to monitor, and the target processing location. The task then enters a loop that repeats at regular intervals for a predetermined total duration. On each iteration, it ensures that the necessary sub‑folders within the processing directory exist, creating them if needed. It then checks whether the expected file is present in the primary source folder; if not, it looks in an alternate source folder. When the file is found, the script examines its last‑modified timestamp to determine if it was created or updated on the current day. If the timestamp indicates a current file, the script copies the file into the designated processing sub‑folder, marks the operation as successful, and exits the loop early. If the file exists but is outdated, an error message is recorded indicating that the file has not been refreshed today. If the file is not found in either location after the allotted time, the task flags that the file was never detected and concludes with an appropriate error indication. Throughout the process, the task uses timed sleeps to control the polling frequency and total wait time.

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
using System.Timers;
using System.IO;
using System.Collections.Generic; 
#endregion

namespace ST_b2589339ab444cf982423303f4033fa2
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

        int iInterval = 60000;
        int iWatch = 0;
        int iCeiling = 0;
       
        // User::Process,User::ProcessFolder,User::ProcessJob,User::SourceFile,User::SourceFolder,User::SourceFolderNorthland
        // User::bFileCurrent,User::bFileExists 
        string process = string.Empty;  //Dts.Variables["User::myStringVariable"].Value.ToString();
        string processFolder = string.Empty;
        string processJob = string.Empty;
        string sourceFile = string.Empty;
        string sourceFolder = string.Empty;
        string sourceFolderNorthland = string.Empty;
        bool bFileCurrent = false;
        bool bFileExists = false; 

        /// <summary>
        /// This method is called when this script task executes in the control flow.
        /// Before returning from this method, set the value of Dts.TaskResult to indicate success or failure.
        /// </summary>
        public void Main()
		{
            iCeiling = iInterval * 5;

            process = Dts.Variables["User::Process"].Value.ToString();
            processFolder = Dts.Variables["User::ProcessFolder"].Value.ToString();
            processJob = Dts.Variables["User::ProcessJob"].Value.ToString();
            sourceFile = Dts.Variables["User::SourceFile"].Value.ToString();
            sourceFolder = Dts.Variables["User::SourceFolder"].Value.ToString();
            sourceFolderNorthland = Dts.Variables["User::SourceFolderNorthland"].Value.ToString();

            while (iCeiling >= iWatch)
            {
                OnTimedEvent();
                if (iCeiling >= iWatch)
                {
                    System.Threading.Thread.Sleep(iInterval);
                }
            }
            
            //Dts.TaskResult = (int)ScriptResults.Success;
		}

        private void OnTimedEvent()
        {
            iWatch += iInterval;

            if (!Directory.Exists(processFolder + @"\" + processJob + @"\"))
            {
                Directory.CreateDirectory(processFolder + @"\" + processJob + @"\");
            }

            if (!Directory.Exists(processFolder + @"\" + processJob + @"\" + process + @"\"))
            {
                Directory.CreateDirectory(processFolder + @"\" + processJob + @"\" + process + @"\");
            }

            //1. watch for the file for 130 minutes 
            // sources: 
            //          SourceFolder + SourceFile 
            //          SourceFolderNorthland + SourceFile 
            //1.1 if file has not come -> fail with bFileExists = false
            if (!Directory.Exists(sourceFolder))
            {
                Directory.CreateDirectory(sourceFolder);
            }

            if (File.Exists(sourceFolder + sourceFile))
            {
                bFileExists = true;

                //1.2 if file has come -> check date stamp 
                //1.2.1 if date stamp is not current - fail with bFileCurrent = false 
                DateTime dt = File.GetLastWriteTime(sourceFolder + sourceFile);
                // Get today at midnight.            
                DateTime today = DateTime.Today;

                if (dt >= today)
                {
                    bFileCurrent = true;
                    //2. copy current file to processing folder: ProcessFolder
                    File.Copy(sourceFolder + sourceFile, processFolder + @"\" + processJob + @"\" + process + @"\" + sourceFile, true);
                    Dts.TaskResult = (int)ScriptResults.Success;
                    iWatch += iCeiling;
                    return;
                }
                else
                {
                    Dts.Variables["User::ErrorMessage"].Value = "The postdates ([User::sourceFolder]) file has not been updated today at " + sourceFolder + ". Please contact Jodi Swenson.";
                }
            }
            else
            {
                // check   sourceFolderNorthland
                if (!Directory.Exists(sourceFolderNorthland))
                {
                    Directory.CreateDirectory(sourceFolderNorthland);
                }

                if (File.Exists(sourceFolderNorthland + sourceFile))
                {
                    bFileExists = true;

                    //1.2 if file has come -> check date stamp 
                    //1.2.1 if date stamp is not current - fail with bFileCurrent = false 
                    DateTime dt = File.GetLastWriteTime(sourceFolderNorthland + sourceFile);
                    // Get today at midnight.            
                    DateTime today = DateTime.Today;

                    if (dt >= today)
                    {
                        bFileCurrent = true;
                        //2. copy current file to processing folder: ProcessFolder
                        File.Copy(sourceFolderNorthland + sourceFile, processFolder + @"\" + processJob + @"\" + process + @"\" + sourceFile, true);
                        Dts.TaskResult = (int)ScriptResults.Success;
                        iWatch += iCeiling;
                        return;
                    }
                    else
                    {
                        Dts.Variables["User::ErrorMessage"].Value = "The postdates ([User::sourceFolderNorthland]) file has not been updated today at " + sourceFolder + ". Please contact Jodi Swenson.";
                    }
                } 
                return;
            }

            if (iWatch >= iCeiling)
            {
                bFileExists = false;
            }
        }

        private List<string> matchFiles(string dirPath, string pat)
        {
            bool bSkip = false;
            List<string> fileToProcess = new List<string>();
            string[] patterns = pat.Split("*".ToCharArray());
            string[] files = new string[] { };
            if (Directory.Exists(dirPath))
            {
                files = Directory.GetFiles(dirPath, pat);
                foreach (string file in files)
                {
                    foreach (string pattern in patterns)
                    {
                        if (file.IndexOf(pattern, StringComparison.OrdinalIgnoreCase) < 0)
                        {
                            bSkip = true;
                            break;
                        }
                    }
                    if (bSkip == false && file.IndexOf(DateTime.Now.ToString("yyyyMMdd")) > 0)
                    {
                        // collect this file 
                        fileToProcess.Add(file);
                    }
                    bSkip = false;
                }
            }
            return fileToProcess;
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

### SCR Copy File to MNSQL5 I DRIVE

The user says for costBy:-
 troutrelated

, that , proficiency can machine
   work

 Bex dla

_Source code stored in compiled binary format — upgrade package to SQL Server 2012+ format to extract._

### SCR Delete files older than 12 hours

The script is an SSIS Script Task written in C# that performs routine cleanup of aging files on several network locations. It begins by defining a helper method that receives a directory path, enumerates all files within that directory, and removes any file whose creation timestamp is more than twelve hours old. Errors encountered during deletion are caught and ignored, on the assumption that the file will be removable once it is no longer locked by another process.

In the main entry point, the helper method is invoked three times, each with a different network folder path, thereby purging files older than twelve hours from those locations. Following that, the script processes a fourth folder with a slightly different rule: it again lists all files, checks each file’s creation time against the twelve‑hour threshold, and then examines the file name for a particular substring (case‑insensitive). If the file is older than twelve hours and does **not** contain the specified substring, it is deleted; otherwise it is retained. As before, any exceptions during the delete operation are swallowed.

After completing the cleanup routine, the script sets the task result to Success, signaling to the SSIS package that the script executed without fatal errors. Overall, the automation ensures that temporary or outdated files are regularly removed from designated directories while preserving certain critical files based on naming conventions.

<details>
<summary>View Source Code</summary>

```csharp
/*
   Microsoft SQL Server Integration Services Script Task
   Write scripts using Microsoft Visual C# 2008.
   The ScriptMain is the entry point class of the script.
*/

using System;
using System.Data;
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms;
using System.IO;

namespace ST_ace62e9e902341c9a0dd6989e1912a7b.csproj
{
    [Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
    public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
    {

        #region VSTA generated code
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

        public void Main()
        {
            // Delete files older than 12 hours for everything in the directory
            string fileDestination1 = "\\\\northland\\Colmgr\\BusinessIntelligenceRpts\\BAMPDC\\";
            string fileDestination2 = "\\\\northland\\Colmgr\\BusinessIntelligenceRpts\\Liquidation_Tracking_Tool\\";
            string fileDestination3 = "\\\\ngi-facs\\dw\\PD\\";
            
            deleteFiles(fileDestination1);
            deleteFiles(fileDestination2);
            deleteFiles(fileDestination3);


            // Delete all files older than 12 hours except where files to keep is specified.            
            string fileDestination4 = "\\\\northland\\Colmgr\\BusinessIntelligenceRpts\\Payments\\";
            string fileToKeep = "PayerAccountMethodTracker";
            string[] fileList = Directory.GetFiles(fileDestination4);

            foreach (string file in fileList)
            {

                if (File.Exists(file))
                {

                    if (File.GetCreationTime(file) < DateTime.Now.AddHours(-12))
                    {

                        try
                        {
                            if (file.IndexOf(fileToKeep, StringComparison.OrdinalIgnoreCase) >= 0)
                            {
                                //MessageBox.Show("keep" + file);
                            }
                            else
                            {
                                //MessageBox.Show("delete" + file);
                                File.Delete(file);
                            }
                        }
                        catch (Exception e)
                        {
                            //MessageBox.Show("error.");                    
                            //do nothing. Files will get deleted when they are no longer in use.
                        }
                    }
                }

            }
        
            Dts.TaskResult = (int)ScriptResults.Success;

        }


        private void deleteFiles(string fileDestination)
        {
            string[] fileList = Directory.GetFiles(fileDestination);

            foreach (string file in fileList)
            {
                if (File.Exists(file))
                {
                    if (File.GetCreationTime(file) < DateTime.Now.AddHours(-12))
                    {
                        try
                        {
                            File.Delete(file);

                        }
                        catch (Exception e)
                        {
                            //MessageBox.Show("error.");                    
                            //do nothing. Files will get deleted when they are no longer in use.
                        }
                    }
                }
            }

        }

    }
}
```

</details>

### SCR Refresh and Reports Group 1

The script task automates the process of opening, refreshing, saving, and closing two Microsoft Excel workbooks located on a network drive. It begins by invoking a helper method for the first workbook, supplying a file path and a wait interval of one minute. Within the helper method, an instance of the Excel application is created, and the specified workbook is opened with options that make it editable, ignore read‑only recommendations, and do not enforce any links or passwords. After opening, the script calls the workbook’s RefreshAll method to update any data connections, queries, or pivot tables it contains. Following the refresh, the thread pauses for the supplied interval to allow the refresh operations to complete. The workbook is then saved, and another pause of the same duration occurs to ensure the save operation finishes. Finally, the workbook is closed without saving changes again, and the COM objects representing the workbook and the Excel application are released to free resources. The same sequence is repeated for a second workbook with a two‑minute wait interval. After both workbooks have been processed, the script sets the task result to Success, indicating that the SSIS package can proceed. This approach ensures that the Excel files are fully updated before any downstream steps rely on their data.

<details>
<summary>View Source Code</summary>

```csharp
/*
   Microsoft SQL Server Integration Services Script Task
   Write scripts using Microsoft Visual C# 2008.
   The ScriptMain is the entry point class of the script.
*/

using System;
using System.Data;
using Microsoft.SqlServer.Dts.Runtime;
using Microsoft.Office.Interop.Excel; //<-- has to be added to References 

namespace ST_c775f91a84db4610866a1baf8832ff8d.csproj
{
    [Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
    public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
    {

        #region VSTA generated code
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

        public void Main()
        {
            //BAMPDCBUSTER_Summary - wait for 1 minutes
            refreshExcel("U:\\BAM\\BAMPDCBuster_Summary.xlsm", 60000);

            //BAMPDCBUSTER - wait for 2 minutes
            refreshExcel("U:\\BAM\\BAMPDCBuster.xlsm", 120000);

            Dts.TaskResult = (int)ScriptResults.Success;
        }

        private void refreshExcel(string fileName, int sleepTime)
        {
            object nullValue = System.Reflection.Missing.Value;
            Microsoft.Office.Interop.Excel.Application excelApp = new Microsoft.Office.Interop.Excel.ApplicationClass();
            Microsoft.Office.Interop.Excel.Workbook excelWB = null;

            excelWB = excelApp.Workbooks.Open(fileName,
               nullValue,  //updatelinks
               false,      //readonly
               nullValue,  //format
               nullValue,  //Password
               nullValue,  //writeResPass
               true,       //ignoreReadOnly
               nullValue,  //origin
               nullValue,  //delimiter
               true,       //editable
               nullValue,  //Notify
               nullValue,  //converter
               nullValue,  //AddToMru
               nullValue,  //Local
               nullValue); //corruptLoad

            excelWB.RefreshAll();

            System.Threading.Thread.Sleep(sleepTime); 

            excelWB.Save();

            System.Threading.Thread.Sleep(sleepTime);
            
            if (excelWB != null)
            {
                excelWB.Close(false, fileName, null);         
                System.Runtime.InteropServices.Marshal.ReleaseComObject(excelWB);
                excelWB = null;
            }
            if (excelApp != null)
            {
                excelApp.Quit();
                System.Runtime.InteropServices.Marshal.ReleaseComObject(excelApp);
                excelApp = null;
            }

        }

    }
}
```

</details>

### SCR Refresh and Reports Group 2

The script is an SSIS Script Task written in C# that automates the process of refreshing two Excel workbooks. It begins by invoking a helper method for each workbook, passing the workbook’s file path and a delay interval measured in milliseconds. Inside the helper method, an instance of the Excel application is created, and the specified workbook is opened in editable mode while ignoring any read‑only recommendations. Once the workbook is loaded, the RefreshAll method is called to update all data connections, queries, and pivot tables contained within the file. After the refresh, the script pauses for the specified interval to allow the refresh operations to complete, then saves the workbook to persist any changes. A second pause follows the save operation before the workbook is closed without prompting for further changes. Throughout the process, the script carefully releases the COM objects associated with the workbook and the Excel application to prevent lingering Excel processes. After both workbooks have been processed, the script sets the task result to Success, indicating that the SSIS package can continue with subsequent steps. The overall purpose is to ensure that the Excel reports are up‑to‑date before they are used downstream in the ETL workflow.

<details>
<summary>View Source Code</summary>

```csharp
/*
   Microsoft SQL Server Integration Services Script Task
   Write scripts using Microsoft Visual C# 2008.
   The ScriptMain is the entry point class of the script.
*/

using System;
using System.Data;
//using System.IO;
using Microsoft.SqlServer.Dts.Runtime;
using Microsoft.Office.Interop.Excel; //<-- has to be added to References 

namespace ST_c775f91a84db4610866a1baf8832ff8d.csproj
{
    [Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
    public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
    {

        #region VSTA generated code
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

        public void Main()
        {

            //Collection Summary - wait for 1 minute seconds
            refreshExcel("U:\\Collection_Summary.xlsm", 60000);

            //BEAT Dasboard - wait for 2 minutes
            refreshExcel("U:\\BEAT\\BEAT_DASHBOARD.xlsm", 120000);


            Dts.TaskResult = (int)ScriptResults.Success;
        }

        private void refreshExcel(string fileName, int sleepTime)
        {
            object nullValue = System.Reflection.Missing.Value;
            Microsoft.Office.Interop.Excel.Application excelApp = new Microsoft.Office.Interop.Excel.ApplicationClass();
            Microsoft.Office.Interop.Excel.Workbook excelWB = null;

            excelWB = excelApp.Workbooks.Open(fileName,
               nullValue,  //updatelinks
               false,      //readonly
               nullValue,  //format
               nullValue,  //Password
               nullValue,  //writeResPass
               true,       //ignoreReadOnly
               nullValue,  //origin
               nullValue,  //delimiter
               true,       //editable
               nullValue,  //Notify
               nullValue,  //converter
               nullValue,  //AddToMru
               nullValue,  //Local
               nullValue); //corruptLoad

            excelWB.RefreshAll();

            System.Threading.Thread.Sleep(sleepTime); 

            excelWB.Save();

            System.Threading.Thread.Sleep(sleepTime); 

            if (excelWB != null)
            {
                excelWB.Close(false, fileName, null);         
                System.Runtime.InteropServices.Marshal.ReleaseComObject(excelWB);
                excelWB = null;
            }
            if (excelApp != null)
            {
                excelApp.Quit();
                System.Runtime.InteropServices.Marshal.ReleaseComObject(excelApp);
                excelApp = null;
            }

        }

    }
}
```

</details>


---

## Event Handlers

_No event handlers._

---

## Tables Involved

| Table | Operation |
|-------|-----------|
| DW_MSTR_DM.dbo.TBL_Customer_PostDates | INSERT |
| DW_STAGING.dbo.dfPostDates | READ |
| \\DFW2-BISQL-001\SSISPackagesProduction\Post Dates Load\PostDates\Collector_PostDates_Detail_dept.csv | INSERT |
| dbo.dfPostDates | INSERT, TRUNCATE |
| dbo.tbl_Customer_PostDates | TRUNCATE |
| dw_mstr_dm.dbo.TBL_Customer_PostDates | READ |

---

## Procedures Involved

| Procedure |
|-----------|
| dbo.usp_InsertTblRptPostdate12Mth |
| dbo.usp_Insert_Tbl_PostDates_Snapshot |
| sp_Insert_Postdates_Hist |

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
