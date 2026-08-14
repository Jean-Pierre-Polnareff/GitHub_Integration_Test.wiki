# usp_63_Rpt_SMS_IDL_Click_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_63_Rpt_SMS_IDL_Click_1 |

---

## Description

The procedure builds a daily summary of SMS‑related interactions for a specific service. It first determines the most recent call date in the source table and defines a one‑month window ending on that date. Using this window, it extracts call records, filters out a specific account number, and creates a series of temporary tables to enrich the data. Through successive steps it fills missing platform identifiers by looking up the most recent non‑null value for each account and name combination, reconciles records where platform information was initially absent, and standardizes account numbers. The enriched call data is then joined with customer dimension tables to attach client identifiers, separating records based on platform and source system flags. Parallelly, it pulls click‑event facts for the same date range, aggregates total and unique clicks per account and date, and combines these metrics with the call data. Calculated fields indicate whether a call resulted in a dialed attempt, a successful connection, or a stop request. After cleaning the target reporting table for the relevant date window, the procedure inserts the final consolidated rows. Finally, it formats a brief email summarizing the number of rows processed and sends it to designated recipients.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @maxdate | DATETIME |
| @mindate | DATETIME |
| @tab | CHAR(1) |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_63_Rpt_SMS_IDL_Click_1"]
    SRC1[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.FactIDNSMSClick")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("Client_Analytics.dbo.RPT_Daily_IDL_Click")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.FactIDNSMSClick |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| Client_Analytics.dbo.RPT_Daily_IDL_Click | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
