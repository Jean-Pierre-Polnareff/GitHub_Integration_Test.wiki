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

This SSIS package is designed to pull updated contact information from the CallMiner REST API and store the results in a JSON‑formatted flat file. First, it establishes an HTTP connection to the CallMiner security endpoint to obtain an authentication token. The token is then saved for use in subsequent API calls. Next, the package determines the date range for which data should be retrieved, typically setting a start date (e.g., January 1, 2019) and using the current date as the end point. Using the acquired token, it enters a loop that repeatedly calls the CallMiner export service, requesting pages of contact records that have changed since the specified start date. Each page of data is routed through a data flow where it is minimally transformed—primarily ensuring the format matches the expected JSON structure—and then appended to a flat file located at a network share. The loop continues until the API indicates that no further pages are available, at which point the package completes, leaving a consolidated JSON file containing all newly or modified contacts for the defined period.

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
    N0["ZS REST API Task Get Token from Call Miner
0, Culture=neutral, PublicKeyToken=1903265a93eae502"]
    N1["SCR Save Token into variable VarToken
Script Task"]
    N2["SCR Set Date Variables
Script Task"]
    N3["FLC Loop until no more pages found
For Loop"]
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
| Flat File Destination | Component |  |
| Data Conversion | Component |  |


---

## Execute SQL Tasks

_No Execute SQL tasks._

---

## Script Tasks

### SCR Save Token into variable VarToken

**Variables Read:** User::VarResponse

**Variables Written:** User::VarToken

_No code extracted._

### SCR Set Date Variables

**Variables Written:** User::VarEndDate,User::VarStartDate

_No code extracted._

### SCR Set Exit Flag

**Variables Read:** User::maxpage,User::pagecounter,User::response

**Variables Written:** User::exitloop

_No code extracted._


---

## Event Handlers

_No event handlers._

---

## Tables Involved

_No tables detected._

---

## Procedures Involved

_No procedures called._

---

## Packages Called

_No packages called._

---

## Point of Contact

analytics@radiusgs.com
