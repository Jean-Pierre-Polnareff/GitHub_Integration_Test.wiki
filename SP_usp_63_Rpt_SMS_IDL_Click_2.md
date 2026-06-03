# usp_63_Rpt_SMS_IDL_Click_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_63_Rpt_SMS_IDL_Click_2 |

---

## Description

The procedure begins by establishing a date window for processing: it identifies the most recent call date for a particular service, then sets the start of the window to the first day of the preceding month. Using this window, it extracts raw call records and SMS click events from fact tables, storing them in temporary tables. A series of transformations are applied to the call data to resolve missing platform identifiers by looking up the most recent non‑null platform value for each account and name combination, and to consolidate records from different sources into a unified set. The unified call data is then joined with a customer dimension to attach client identifiers, separating records based on platform type and source system flags. Aggregated click metrics—total clicks and unique clicks—are computed per account and date from the click data. These metrics, along with derived flags indicating whether a call resulted in a dialed attempt, a successful connection, or a stop request, are combined with the call records. The final dataset is inserted into a reporting table, replacing any existing rows for the same date range. The procedure logs the number of rows processed, constructs an email summary with the count and date information, and sends the notification to designated recipients if any data was processed.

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
    PROC["usp_63_Rpt_SMS_IDL_Click_2"]
    SRC1[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.FactIDNSMSClick")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC4[("dbo.#IDLClickDataRaw")] --> PROC
    SRC5[("dbo.#IDLClickDataRaw_1")] --> PROC
    SRC6[("dbo.#IDLRcDataRaw")] --> PROC
    SRC7[("dbo.#IDLRcDataRaw_1")] --> PROC
    SRC8[("dbo.#IDLRcDataRaw_2")] --> PROC
    SRC9[("dbo.#IDLRcDataRaw_3")] --> PROC
    SRC10[("dbo.#IDLRcDataRaw_4")] --> PROC
    SRC11[("dbo.#IDLRcDataRaw_N")] --> PROC
    SRC12[("dbo.#IDLRcDataRaw_N1")] --> PROC
    SRC13[("dbo.#IDLRcDataRaw_N2")] --> PROC
    SRC14[("dbo.#IDLRcDataRaw_N4")] --> PROC
    SRC15[("dbo.#IDLRcDataRaw_N5")] --> PROC
    SRC16[("dbo.#IDLRcDataRaw_N6")] --> PROC
    SRC17[("dbo.#IDLRcData_1")] --> PROC
    SRC18[("dbo.#TotClicks")] --> PROC
    SRC19[("dbo.#UniqClicks")] --> PROC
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
| dbo.#IDLClickDataRaw |
| dbo.#IDLClickDataRaw_1 |
| dbo.#IDLRcDataRaw |
| dbo.#IDLRcDataRaw_1 |
| dbo.#IDLRcDataRaw_2 |
| dbo.#IDLRcDataRaw_3 |
| dbo.#IDLRcDataRaw_4 |
| dbo.#IDLRcDataRaw_N |
| dbo.#IDLRcDataRaw_N1 |
| dbo.#IDLRcDataRaw_N2 |
| dbo.#IDLRcDataRaw_N4 |
| dbo.#IDLRcDataRaw_N5 |
| dbo.#IDLRcDataRaw_N6 |
| dbo.#IDLRcData_1 |
| dbo.#TotClicks |
| dbo.#UniqClicks |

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
