# CallMiner_ImportJSONFileToSQL

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | CallMiner_ImportJSONFileToSQL |
| Project | CallMiner |
| Created By | NORTHLAND\lzuleger |
| Created Date | 3/28/2016 1:18:07 PM |
| Last Modified Version | 10.0.6556.0 |

---

## Description

This SSIS package automates the ingestion of CallMiner JSON output files into a staging area for further processing. It begins by monitoring a designated folder for the arrival of a new JSON file. Once a file is detected, the package prepares the destination staging tables by removing any existing data to ensure a clean load. The JSON file is then read, and its contents are parsed and distributed across several staging tables that correspond to different logical groupings of the call‑center data, such as attributes, sections, categories, scores, and score components. Each table receives the relevant subset of information extracted from the JSON structure, allowing the raw file to be broken down into a relational format suitable for downstream ETL processes. If no JSON file is found during the monitoring period, the package sends an email notification to alert the appropriate personnel. After the data has been successfully loaded, the package moves the processed JSON file to an archive or backup location and may rename it to reflect the processing date, ensuring that the source folder remains ready for the next file arrival. This workflow provides a reliable, repeatable mechanism for loading CallMiner JSON exports into the data warehouse staging schema.

---

## Variables

| Variable | Value |
|----------|-------|
| VarFileDate | 20160411 |
| VarNewFileName | JSON_Output_20160411.txt |
| VarSourceFilePath | \\MNSQL5\L$\VendorDailyFiles\CallMiner\JSON_Output.txt |

---

## Connections

| Name | Type | Connection String |
|------|------|------------------|
| CM_SMTP | SMTP | SmtpServer=mnexch2010.northlandgroup.com;UseWindowsAuthentication=False;EnableSsl=False; |
| MNSQL5.DW_STAGING | OLE DB | Data Source=MNSQL5;Initial Catalog=DW_STAGING;Provider=SQLNCLI10.1;Integrated Security=SSPI;Application Name=SSIS-Import |

---

## File Sources

_No file sources._

---

## Control Flow

```mermaid
flowchart TD
    N0["FWT Check for JSON_Output
File Watcher Task"]
    N1["SQL Set VarFileDate
Execute SQL Task"]
    N2["SQL Truncate Staging Tables
Execute SQL Task"]
    N3["DFT Load JSON_Output to  DW_Staging dfCallMinerAttributes
Data Flow Task"]
    N4["DFT Load JSON to DW_Staging dfCallMinerSection
Data Flow Task"]
    N5["DFT Load JSON to DW_Staging dfCallMinerCategory
Data Flow Task"]
    N6["DFT Load JSON to DW_Staging dfCallMinerScores
Data Flow Task"]
    N7["DFT Load JSON into DW_Staging dfCallMinerScoreComponent
Data Flow Task"]
    N8["SM_Email No File
Send Mail Task"]
    N9["SC Move File and Rename
Sequence Container"]
    N3 -->|"Completion"| N4
    N2 -->|"Completion"| N3
    N4 -->|"Completion"| N5
    N5 -->|"Completion"| N6
    N6 -->|"Completion"| N7
    N7 -->|"Completion"| N9
    N1 -->|"Completion"| N2
    N0 -->|"Completion"| N1
    N0 -->|"Completion"| N8
```

---

## Data Flow

### DFT Load JSON_Output to  DW_Staging dfCallMinerAttributes

| Component | Type | Detail |
|-----------|------|--------|
| JSON Source JSON_Output Text File | Component |  |
| DW_Staging dfCallMinerAttribute | Component | [dbo].[dfCallMinerAttribute] |

### DFT Load JSON to DW_Staging dfCallMinerSection

| Component | Type | Detail |
|-----------|------|--------|
| JSON Source JSON_Output Text File | Component |  |
| DW_Staging dfCallMinerSection | Component | [dbo].[dfCallMinerSection] |

### DFT Load JSON to DW_Staging dfCallMinerCategory

| Component | Type | Detail |
|-----------|------|--------|
| JSON Source JSON_Output Text File | Component |  |
| DW_Staging dfCallMinerCategory | Component | [dbo].[dfCallMinerCategory] |

### DFT Load JSON to DW_Staging dfCallMinerScores

| Component | Type | Detail |
|-----------|------|--------|
| JSON Source JSON_Output Text File | Component |  |
| DW_Staging dfCallMinerScore | Component | [dbo].[dfCallMinerScore] |

### DFT Load JSON into DW_Staging dfCallMinerScoreComponent

| Component | Type | Detail |
|-----------|------|--------|
| JSON Source JSON_Output Text File | Component |  |
| DW_Staging dfCallMinerScoreComponent | Component | [dbo].[dfCallMinerScoreComponent] |


---

## Execute SQL Tasks

### Execute SQL Task

```sql
SELECT FileDate = CONVERT(VARCHAR(10), GETDATE()-1, 112);
```

### Execute SQL Task

```sql
TRUNCATE TABLE dbo.dfCallMinerAttribute;
TRUNCATE TABLE dbo.dfCallMinerCategory;
TRUNCATE TABLE dbo.dfCallMinerScore;
TRUNCATE TABLE dbo.dfCallMinerScoreComponent;
TRUNCATE TABLE dbo.dfCallMinerSection;
```


---

## Script Tasks

_No Script tasks._

---

## Event Handlers

_No event handlers._

---

## Tables Involved

| Table | Operation |
|-------|-----------|
| dbo.dfCallMinerAttribute | TRUNCATE |
| dbo.dfCallMinerCategory | TRUNCATE |
| dbo.dfCallMinerScore | TRUNCATE |
| dbo.dfCallMinerScoreComponent | TRUNCATE |
| dbo.dfCallMinerSection | TRUNCATE |

---

## Procedures Involved

_No procedures called._

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
