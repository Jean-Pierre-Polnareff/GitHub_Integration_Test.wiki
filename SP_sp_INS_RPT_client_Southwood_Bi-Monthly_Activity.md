# sp_INS_RPT_client_Southwood_Bi-Monthly_Activity

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_RPT_client_Southwood_Bi-Monthly_Activity |

---

## Description

The stored procedure [dbo].[sp_INS_RPT_client_Southwood_Bi-Monthly_Activity] generates a bi-monthly activity report for the Southwood client by extracting, transforming, and loading data from multiple sources into a formatted Excel report. It begins by setting up variables for file naming, paths, and email subject. The core logic involves creating temporary tables to gather customer account details, original creditor information, status updates, communication history (calls, SMS, emails, letters), payment data, and promise commitments from Artiva CRM (via linked server) and the data warehouse (DW_MSTR_DM). 

The procedure first extracts customer identifiers and original account numbers from ARACCOUNT for specific client IDs (STHWOD, STHWD2, etc.). It then retrieves mailing flags and refines them to determine MVN letter types. Next, it fetches the most recent action code per customer and processes account status updates through a loop that dynamically queries status changes for each customer. 

Subsequent steps combine this data with SCRA dates, action details, and status information. The procedure then enriches customer records with debtor/comaker details, status descriptions, and dates from dimension tables. Communication metrics are derived: call summaries (total, first/last attempts, RPC counts), last SMS/email/letter dates, and a consolidated last worked date. Payment and promise data are aggregated to calculate periodic payment amounts and total paid to date. 

Finally, the procedure formats the consolidated data into the #final table, truncates and populates the reporting table [RPT_client_Southwood_Bi-Monthly_Activity], exports the data to an Excel file using a template, and sends the report via email to designated recipients. The report includes fields like account numbers, creditor details, status, dates, balances, communication timelines, and payment metrics, all formatted for readability in Excel. The entire process ensures a comprehensive, up-to-date snapshot of Southwood account activities for stakeholder distribution.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @dtFeedDate | DATETIME | INPUT |
| @vTemplate | VARCHAR(150) | INPUT |
| @vSQL | VARCHAR(8000) | INPUT |
| @vSubject | VARCHAR(500) | INPUT |
| @vFile | VARCHAR(255) | INPUT |

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @avFeedName | VARCHAR |
| @dtFeedDate | DATETIME |
| @vTemplate | VARCHAR(150) |
| @vSQL | VARCHAR(8000) |
| @vSubject | VARCHAR(500) |
| @vFile | VARCHAR(255) |
| @totcnt | VARCHAR |
| @Counter | INT |
| @OutputTable | TABLE |
| @tab | CHAR(1) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_INS_RPT_client_Southwood_Bi-Monthly_Activity"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Bi-Monthly_Activity'")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimStatusCode")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerPostdate")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.Radius_EmailReportData")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.dimcomaker")] --> PROC
    SRC12[("SQLUser.ARACCOUNT")] --> PROC
    SRC13[("SQLUser.ARACCTAUD")] --> PROC
    SRC14[("SQLUser.ARACTIVITYCD")] --> PROC
    SRC15[("SQLUser.ARACTIVITYHIST")] --> PROC
    SRC16[("SQLUser.ARENTITY")] --> PROC
    SRC17[("SQLUser.ARRELATIONSHIP")] --> PROC
    SRC18[("SQLUser.STFIELDAUD")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Bi-Monthly_Activity")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Bi-Monthly_Activity' |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.DimStatusCode |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.FactCustomerPostdate |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.Radius_EmailReportData |
| DW_MSTR_DM.dbo.dimcomaker |
| SQLUser.ARACCOUNT |
| SQLUser.ARACCTAUD |
| SQLUser.ARACTIVITYCD |
| SQLUser.ARACTIVITYHIST |
| SQLUser.ARENTITY |
| SQLUser.ARRELATIONSHIP |
| SQLUser.STFIELDAUD |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Bi-Monthly_Activity | INSERT, TRUNCATE |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
