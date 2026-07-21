# usp_Radius_call_Stats

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Radius_call_Stats |

---

## Description

This stored procedure refreshes the RadiusCallStats table in the CLIENT_ANALYTICS database with aggregated call‑volume statistics for the past week. It first gathers raw call records from the Call_History_Fact table, filtering them to the recent date range, and places the result into a temporary working set. From this set it removes any existing rows for the client ‘Northland_Group’ that match the dates present in the temporary data, then inserts new summary rows that count calls grouped by date, service name, service type, and transaction direction (inbound or outbound). The insert supplies placeholder values for call‑center identifiers and other fields that are not available in the source fact table.

Next, the procedure repeats a similar process using the RadiusCall table, which contains richer call‑center details. It again clears out any existing rows for all clients except ‘Northland_Group’ that correspond to the dates found in this second temporary set, and then inserts aggregated counts that preserve the full set of dimensions—call‑center name and ID, client name, service attributes, transaction type, and the source file name—while totalling the records for each grouping. By alternating between the two source tables and applying client‑specific delete‑then‑insert logic, the procedure ensures that RadiusCallStats contains up‑to‑date, client‑specific summaries for Northland_Group and comprehensive, for all other clients, based on the most recent week.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @StartDate | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_Radius_call_Stats"]
    SRC1[("DW_MSTR_DM.dbo.Call_History_Fact")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RadiusCallStats")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.Call_History_Fact |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RadiusCallStats | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
