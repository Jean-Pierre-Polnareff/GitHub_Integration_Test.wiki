# usp_client_BridgeCrest_MUM_Uverse_Primary_Inbound_SMS_CTA4_Calls_Daily

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_client_BridgeCrest_MUM_Uverse_Primary_Inbound_SMS_CTA4_Calls_Daily |

---

## Description

This stored procedure gathers recent inbound call data related to a specific service for Bridgecrest accounts and prepares a daily report. It first defines a date range covering the last seven days. Then it creates a temporary set of Bridgecrest customer records by joining customer and client dimensions, filtering for a particular client stream and source system. Using that set, it extracts call records from a radius call table that match the service name “MUM_Uverse Primary Inbound SMS CTA4”, normalizes account numbers, and enriches the calls with customer‑level information such as placement date, balance, and state. The enriched call rows are inserted into a reporting table, but only those whose session identifiers are not already present, ensuring the table accumulates new entries without duplication. After the insert, the procedure copies the reporting table into a global temporary table to verify that new data exists. If rows are found, it constructs an email with a subject line, a brief summary indicating the total number of calls collected, and a message directing the recipient to an attached CSV file. The email includes the full query result as an attachment, using tab‑separated values and no extra padding. Finally, the procedure cleans up temporary objects and completes the execution, delivering an automated daily snapshot of the specified inbound call activity for Bridgecrest.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @enddate | DATE | INPUT |

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @startdate | DATE |
| @enddate | DATE |
| @tab | CHAR(1) |
| @callcount | VARCHAR(10) |
| @body1 | VARCHAR(1000) |
| @query | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_client_BridgeCrest_MUM_Uverse_Primary_Inbound_SMS_CTA4_Calls_Daily"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_BrdgeCrest_Daily_Inbound'")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_BrdgeCrest_Daily_Inbound")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_BrdgeCrest_Daily_Inbound' |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_BrdgeCrest_Daily_Inbound | INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
