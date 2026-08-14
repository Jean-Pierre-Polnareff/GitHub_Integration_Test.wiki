# usp_63_Rpt_SMS_IDL_Click

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_63_Rpt_SMS_IDL_Click |

---

## Description

The procedure begins by establishing a date window for processing, using the most recent call date to define a start and end boundary. It then extracts call records for a specific service, filtering out a particular account number, and stores them in a temporary workspace. Subsequent steps enrich these records by examining the sequence of livevox results per account, flagging certain response patterns, and filling missing platform identifiers by looking up the most recent non‑null platform value for the same account and name. The workflow repeats this enrichment for records where the platform remains null, pulling in additional call data and applying the same fill‑logic.

Next, the procedure transforms account numbers, removes a prefix, and joins the enriched call data with customer dimension information to attach client identifiers, separating records based on platform and source system flags. It also pulls click‑through data from a fact table within the same date range, linking clicks to calls via account and client IDs, then aggregates total and unique click counts per date and account.

These aggregates are joined back to the call‑level data, and additional calculated columns are generated to indicate whether a call was dialed, connected, or resulted in a stop response. The final dataset is inserted into a reporting table after clearing any existing rows for the same date window. Finally, the procedure logs the number of rows processed, composes an email summary with subject and body, and sends the notification when rows were added. The overall purpose is to produce a daily summary of call activity and associated SMS click metrics for downstream reporting.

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
    PROC["usp_63_Rpt_SMS_IDL_Click"]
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
