# rpt_transfer_mnsql5

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | rpt_transfer_mnsql5 |

---

## Description

The stored procedure is designed to refresh a set of reporting tables in the local client_analytics database by pulling the latest summary data from a remote server identified as MNSQL5.NORTHLANDGROUP.COM. It begins by ensuring that any row‑count messages are suppressed, then proceeds through a series of three data‑transfer blocks. For each target table—EmailRPT_Clicks, EmailRPT_MonthClientLetter, and EmailRPT_daily—the procedure first removes all existing rows with a TRUNCATE statement, then populates the table with a complete copy of the corresponding view from the remote analytics database using an INSERT … SELECT * operation. This effectively replaces the local snapshots with the most current aggregates from the source system, making the data available for downstream reporting processes. After the data loads are complete, the script grants a collection of permissions on the procedure itself to several domain accounts. These grants include the ability to view the object's definition, to execute the procedure, and to alter its definition, thereby allowing the designated users to run the refresh job, inspect its implementation, and modify it as needed while maintaining appropriate security boundaries. Overall, the routine automates the periodic synchronization of key email‑reporting summary tables from a remote analytics environment into a local reporting schema.

---

## Parameters

_No parameters._

---

## Declared Variables

_No declared variables._

---

## Data Lineage

```mermaid
flowchart LR
    PROC["rpt_transfer_mnsql5"]
    SRC1[("10.120.0.34.analytics.dbo.vw_client_USBank_firstRPC")] --> PROC
    SRC2[("MNSQL5.NORTHLANDGROUP.COM.ANALYTICS.dbo.vw_EmailRPT_Clicks")] --> PROC
    SRC3[("MNSQL5.NORTHLANDGROUP.COM.analytics.dbo.vw_EmailRPT_MonthClientLetter")] --> PROC
    SRC4[("MNSQL5.NORTHLANDGROUP.COM.analytics.dbo.vw_EmailRPT_daily")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.EmailRPT_Clicks")]
    PROC --> TGT2[("client_analytics.dbo.EmailRPT_MonthClientLetter")]
    PROC --> TGT3[("client_analytics.dbo.EmailRPT_daily")]
    PROC --> TGT4[("CLIENT_ANALYTICS.dbo.client_USBank_firstRPC")]
```

---

## Read Tables

| Table |
|-------|
| 10.120.0.34.analytics.dbo.vw_client_USBank_firstRPC |
| MNSQL5.NORTHLANDGROUP.COM.ANALYTICS.dbo.vw_EmailRPT_Clicks |
| MNSQL5.NORTHLANDGROUP.COM.analytics.dbo.vw_EmailRPT_MonthClientLetter |
| MNSQL5.NORTHLANDGROUP.COM.analytics.dbo.vw_EmailRPT_daily |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.EmailRPT_Clicks | INSERT, TRUNCATE |
| client_analytics.dbo.EmailRPT_MonthClientLetter | INSERT, TRUNCATE |
| client_analytics.dbo.EmailRPT_daily | INSERT, TRUNCATE |
| CLIENT_ANALYTICS.dbo.client_USBank_firstRPC | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
