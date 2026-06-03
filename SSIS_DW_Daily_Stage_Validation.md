# DW_Daily_Stage_Validation

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | DW_Daily_Stage_Validation |
| Project | CallMiner |
| Created By | CORP\vladislav.pilipets |
| Created Date | 11/8/2019 12:21:37 AM |
| Last Modified Version | 15.0.1100.123 |

---

## Description

The DW_Daily_Stage_Validation package is designed to verify and finalize the daily staging process in the data warehouse environment. It begins by executing a script task that checks the daily record counts and overall process status to ensure that the expected data volumes have been loaded into the staging area. Following this validation, the package switches the deployment setting to production by updating a configuration flag, indicating that subsequent operations should treat the environment as live. The core of the package then runs a sequence of stored procedures within a sequence container. These procedures populate various historical and fact tables, including customer account payment history, collection time history, audit updates, promise audit records, contact code history, co‑maker lookup, and outstanding balance facts. After the data insertions are complete, the package updates statistics on the relevant tables to optimize query performance. No data flows or file sources are involved; the package relies entirely on SQL Server stored procedures and a single script task for its logic. Overall, the package ensures that daily staging data is correctly validated, persisted into the warehouse, and ready for downstream reporting and analysis.

---

## Variables

_No variables._

---

## Connections

| Name | Type | Connection String |
|------|------|------------------|
| DW_MSTR_DM | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{9B02 |
| DW_MSTR_DM OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_MSTR_DM;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |
| DW_STAGING | ADO.NET | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Integrated Security=True;Application Name=SSIS-DWDailyUpdate-{223A |
| DW_STAGING OLEDB | OLE DB | Data Source=dfw2-BISQL-001;Initial Catalog=DW_STAGING;Provider=SQLNCLI11.1;Integrated Security=SSPI;Auto Translate=False |

---

## File Sources

_No file sources._

---

## Control Flow

```mermaid
flowchart TD
    N0["Check_DailyRecordCounts_ProcessStatus
Script Task"]
    N1["DW_Setting to Production
Execute SQL Task"]
    N2["Sequence Container
Sequence Container"]
    N3["sp_applyauditupdates
Execute SQL Task"]
    N4["sp_ApplyAudit_PROMISES
Execute SQL Task"]
    N5["sp_InsertCONTACT_CODE_HISTORY_FACT
Execute SQL Task"]
    N6["sp_InsertLU_COMAKER
Execute SQL Task"]
    N7["sp_InsertOUTSTANDING_BALANCE_FACT
Execute SQL Task"]
    N8["sp_updatestats
Execute SQL Task"]
    N1 -->|"Success"| N7
    N8 -->|"Success"| N0
    N5 -->|"Success"| N6
    N3 -->|"Success"| N4
    N4 -->|"Success"| N8
    N2 -->|"Success"| N5
    N6 -->|"Success"| N3
    N7 -->|"Success"| N2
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

### sp_InsertCUST_ACCTPDA_HIST

```sql
EXEC sp_InsertCUST_ACCTPDA_HIST
```

### sp_InsertCUST_COLL_TIME_HIST

```sql
EXEC sp_InsertCUST_COLL_TIME_HIST
```

### sp_applyauditupdates

```sql
EXEC sp_ApplyAuditUpdates
```

### sp_ApplyAudit_PROMISES

```sql
EXEC sp_ApplyAudit_PROMISES
```

### sp_InsertCONTACT_CODE_HISTORY_FACT

```sql
EXEC sp_InsertCONTACT_CODE_HISTORY_FACT
```

### sp_InsertLU_COMAKER

```sql
EXEC sp_InsertLU_COMAKER
```

### sp_InsertOUTSTANDING_BALANCE_FACT

```sql
EXEC sp_InsertOUTSTANDING_BALANCE_FACT
```

### sp_updatestats

```sql
EXEC sp_updatestats
```


---

## Script Tasks

### Check_DailyRecordCounts_ProcessStatus

The script is designed to verify consistency of a specific metric across recent processing records. It begins by obtaining a connection to a staging database from the package’s connection manager collection. Using that connection, it constructs and executes a SQL query that selects a count field from a status table for today’s date and a predefined set of process identifiers. The query results are loaded into an in‑memory data set. The script then iterates through the rows returned by the query, examining the count value in each row. For the first row, it records the count as a reference point. For each subsequent row, it compares the current row’s count with the reference value. If any row’s count differs from the reference, the script marks the task as having failed; otherwise, after checking all rows, it marks the task as successful. Throughout the execution, the script ensures that all database resources are properly disposed of via using statements. The final outcome is communicated back to the package by setting the appropriate task result value, allowing downstream components to react based on whether the incoming record counts were uniform across the selected processes.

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
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms;
#endregion

namespace ST_2864e28ac2894c5290843eaa0bee226b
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
            using (SqlConnection sqlConn = Dts.Connections["DW_STAGING"].AcquireConnection(Dts.Transaction) as SqlConnection)
            {
                using (SqlCommand sqlCmd = new SqlCommand("Select IncomingRecordCount From ProcessStatus Where ProcessedDate > DATEADD(dd, 0, DATEDIFF(dd, 0, GETDATE())) AND ProcessId in (1,2,3,4,5)", sqlConn))
                {
                    using (SqlDataAdapter sqlAdapter = new SqlDataAdapter(sqlCmd))
                    {
                        using (DataSet dataSet = new DataSet())
                        {
                            sqlAdapter.Fill(dataSet);
                            DataRow dataRow;
                            string previousCount = String.Empty;
                            for (int i = 0; i <= dataSet.Tables[0].Rows.Count - 1; i++)
                            {
                                dataRow = dataSet.Tables[0].Rows[i];
                                string currentCount = dataRow.ItemArray[0].ToString();
                                if (i == 0)
                                {
                                    previousCount = currentCount;
                                }
                                else
                                {
                                    if (previousCount != currentCount)
                                    {
                                        Dts.TaskResult = (int)ScriptResults.Failure;
                                    }
                                    else
                                    {
                                        Dts.TaskResult = (int)ScriptResults.Success;
                                    }
                                }
                            }
                        }
                    }
                }
            }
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

_No tables detected._

---

## Procedures Involved

| Procedure |
|-----------|
| sp_ApplyAuditUpdates |
| sp_ApplyAudit_PROMISES |
| sp_InsertCONTACT_CODE_HISTORY_FACT |
| sp_InsertCUST_ACCTPDA_HIST |
| sp_InsertCUST_COLL_TIME_HIST |
| sp_InsertLU_COMAKER |
| sp_InsertOUTSTANDING_BALANCE_FACT |
| sp_updatestats |

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
