# CallMiner_ImportJSONFromNewAPI

---

## Package Info

| Property | Value |
|----------|-------|
| Package Name | CallMiner_ImportJSONFromNewAPI |
| Project | CallMiner |
| Created By | NORTHLAND\lzuleger |
| Created Date | 3/28/2016 1:18:07 PM |
| Last Modified Version | 10.0.6556.0 |

---

## Description

The SSIS package is designed to pull updated contact information from the CallMiner API and store it as a JSON file for downstream processing. It begins by establishing a secure connection to the CallMiner authentication service to obtain an access token, which is then used to authorize subsequent API calls. The package determines the appropriate date range for the data extraction, typically starting from a predefined baseline date up to the current day, ensuring that only records that have changed since the last run are retrieved. Using the token, it repeatedly queries the CallMiner export endpoint, iterating through paginated results until no additional pages of data are returned. Each page of contact data, received in JSON format, is appended to a flat file located on a network share. The file accumulates all changed contact records over the specified period, creating a consolidated JSON output that can be consumed by other systems or processes for further analysis, reporting, or integration. The overall flow ensures reliable, incremental retrieval of contact updates while handling authentication and pagination automatically.

---

## Variables

| Variable | Value |
|----------|-------|
| exitloop | 0 |
| maxpage | 100000 |
| pagecounter | 1 |
| response |  |
| VarEndDate | 01/02/2019 |
| VarResponse |  |
| VarStartDate | 01/01/2019 |
| VarToken | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOi8vYXBpLmNhbGxtaW5lci5uZXQiLCJhdWQiOiJodHRwOi8vYXBpLmNhbGxtaW5lci5uZXQiLCJuYmYiOjE1NDY2MjgwNTMsImV4cCI6MTU0NjYyOTg1MywidW5pcXVlX25hbWUiOiJhcGl1c2VyQG5vcnRobGFuZGdyb3VwLmNvbSIsImVtYWlsIjoiYXBpdXNlckBub3J0aGxhbmRncm91cC5jb20iLCJhY3RvcnQiOiJub3J0aGxhbmRncm91cCIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL2xvY2FsaXR5IjoiZW4tVVMiLCJyb2xlIjpbIkFkbWluaXN0cmF0b3IiLCJQZXJmb3JtYW5jZSBNb25pdG9yaW5nIiwiUGVyZm9ybWFuY2UgQ29hY2hpbmciLCJDb250ZW50IE1hbmFnZW1lbnQiLCJIaWVyYXJjaHkgQ29uZmlndXJhdGlvbiIsIlJlYWwgVGltZSBDb2FjaGluZyJdLCJncm91cHNpZCI6IkFkbWluaXN0cmF0b3IiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL2V4cGlyYXRpb24iOiIwMS8wNC8yMDE5IDE5OjI0OjEzIiwiaHR0cDovL3NjaGVtYXMueG1sc29hcC5vcmcvd3MvMjAwNS8wNS9pZGVudGl0eS9jbGFpbXMvYW5vbnltb3VzIjoiIn0.4JZIJTOAHsrnYaWzCoxo21us9hn1DCF9i7SC1YDoEFM |

---

## Connections

| Name | Type | Connection String |
|------|------|------------------|
| CM FF JSON_Output | Flat File | \\MNSQL5\L$\VendorDailyFiles\CallMiner\JSON_Output.txt |
| HTTP 1 | HTTP | Url=https://sapi.callminer.net/security/getToken;CredentialType=Windows;UserName=;Timeout=100000;SoapWssPasswordType=Not |
| HTTP GetData | HTTP | Url=https://feapi.callminer.net/api/v2/export/LastUpdated?startdate=01/01/2019&stopdate=01/02/2019&page=1&records=50&dir |

---

## File Sources

| File | Path |
|------|------|
| CM FF JSON_Output | \\MNSQL5\L$\VendorDailyFiles\CallMiner\JSON_Output.txt |

---

## Control Flow

```mermaid
flowchart TD
    N0["ZS REST API Task Get Token from Call Miner"]
    N1["SCR Save Token into variable VarToken"]
    N2["SCR Set Date Variables"]
    subgraph N3["FLC Loop until no more pages found"]
        N4["ZS REST API Task Get JSON response"]
        N5["SCR Set Exit Flag"]
        N6("DFT Get Contacts Changed Since and put into JSON file")
    end
    N5 -->|"Failure"| N6
    N4 -->|"Completion"| N5
    N1 -->|"Completion"| N2
    N0 -->|"Completion"| N1
    N2 -->|"Completion"| N3
```

---

## Data Flow

### DFT Get Contacts Changed Since and put into JSON file

| Component | Type | Detail |
|-----------|------|--------|
| JSON Source | Component |  |
| Flat File Destination | Component | \\MNSQL5\L$\VendorDailyFiles\CallMiner\JSON_Output.txt |
| Data Conversion | Component |  |


---

## Execute SQL Tasks

_No Execute SQL tasks._

---

## Script Tasks

### SCR Save Token into variable VarToken

**Variables Read:** User::VarResponse

**Variables Written:** User::VarToken

The input provided does not contain any readable C# source code for an SSIS Script Task; instead, it presents a placeholder marker indicating binary data. Because the actual script content is absent, there is no executable logic, control flow, or data manipulation to examine. Consequently, it is impossible to determine what the script intends to accomplish within the SSIS package, such as reading or writing variables, interacting with external systems, performing calculations, or handling errors. Without the source statements, we cannot identify whether the script uses predefined SSIS object model components like Dts.Variables, Dts.Connections, or Dts.EventFire, nor can we assess any conditional branching, looping, or exception handling that might be present. In a typical SSIS Script Task, the code would be encapsulated within the Main method of a class that inherits from Microsoft.SqlServer.Dts.Tasks.ScriptObject.VSTARTScriptObjectBase, and it would interact with the package’s runtime environment through the Dts object. Since no such code is visible, any description of functionality would be speculative and therefore inappropriate to provide. The appropriate conclusion is that the script cannot be analyzed or explained until the actual C# code is made available for review.

_Source code stored in compiled binary format — upgrade package to SQL Server 2012+ format to extract._

### SCR Set Date Variables

**Variables Written:** User::VarEndDate,User::VarStartDate

The input provided does not contain any C# script task code to analyze; it consists only of the placeholder text "_BINARY_". Because a script task’s behavior is defined entirely by the C# code it encloses—such as data manipulation, control flow decisions, interactions with SSIS variables, file system operations, or calls to external services—without that code there is nothing to interpret or describe. Consequently, a meaningful explanation of what the script accomplishes at a high level cannot be generated. To fulfill the request, the actual C# source that resides inside the Script Task editor would need to be supplied. Only then could the summary detail how the script processes inputs, modifies outputs, handles errors, or integrates with the broader SSIS package, all while adhering to the required style of avoiding specific variable names and focusing on the script’s functional purpose. In the absence of the code, any attempt to describe its functionality would be speculative and therefore outside the bounds of a factual script analysis.

_Source code stored in compiled binary format — upgrade package to SQL Server 2012+ format to extract._

### SCR Set Exit Flag

**Variables Read:** User::maxpage,User::pagecounter,User::response

**Variables Written:** User::exitloop

No C# script task code was provided in the input, so there is no specific script to analyze or describe. Without the actual code, it is not possible to detail what the script accomplishes at a high level, outline its functionality, or discuss any operations it performs. To fulfill the request for an explanation, the relevant script content would need to be supplied. Once the code is available, a thorough explanation could be given that covers its purpose, the steps it executes, and the outcomes it produces within the SSIS package context. Until then, any description would be speculative and not based on the actual script provided. Therefore, the appropriate response is to indicate the absence of the script and note that an explanation cannot be generated without it.

_Source code stored in compiled binary format — upgrade package to SQL Server 2012+ format to extract._


---

## Event Handlers

_No event handlers._

---

## Tables Involved

| Table | Operation |
|-------|-----------|
| \\MNSQL5\L$\VendorDailyFiles\CallMiner\JSON_Output.txt | INSERT |

---

## Procedures Involved

_No procedures called._

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
