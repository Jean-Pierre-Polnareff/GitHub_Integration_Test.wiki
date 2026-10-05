# rpt_transfer_mnsql5_daily

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | rpt_transfer_mnsql5_daily |

---

## Description

The stored procedure is designed to synchronize summary data from a remote analytics database into a local reporting schema. It begins by ensuring that any existing rows in the target tables are removed using a truncate operation, thereby preparing clean destinations for the incoming data. Following the cleanup, the procedure pulls the complete result sets from predefined views or tables located on the remote server and inserts them into the corresponding local tables. This pattern is repeated for several distinct data sets, each representing a different reporting facet such as click‑through statistics, monthly client letters, daily activity logs, and specific USBank first‑RPC metrics, both in aggregate and daily granularity. After the data transfer steps are completed, the procedure concludes with a series of permission statements that grant various security principals the ability to view the procedure’s definition, execute it, and alter its definition as needed. Overall, the routine provides a reliable, repeatable mechanism for keeping local reporting tables up to date with the latest summary information sourced from a remote system, while controlling who can interact with the procedure.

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
    PROC["rpt_transfer_mnsql5_daily"]
    SRC1[("10.120.0.34.analytics.dbo.vw_EmailRPT_Clicks")] --> PROC
    SRC2[("10.120.0.34.analytics.dbo.vw_EmailRPT_MonthClientLetter")] --> PROC
    SRC3[("10.120.0.34.analytics.dbo.vw_EmailRPT_daily")] --> PROC
    SRC4[("MNSQL5.NORTHLANDGROUP.COM.analytics.dbo.RPT_USBank_first_RPC")] --> PROC
    SRC5[("MNSQL5.NORTHLANDGROUP.COM.analytics.dbo.RPT_USBank_first_RPC_day")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.EmailRPT_Clicks")]
    PROC --> TGT2[("client_analytics.dbo.EmailRPT_MonthClientLetter")]
    PROC --> TGT3[("client_analytics.dbo.EmailRPT_daily")]
    PROC --> TGT4[("CLIENT_ANALYTICS.dbo.client_USBank_firstRPC")]
    PROC --> TGT5[("CLIENT_ANALYTICS.dbo.client_USBank_firstRPC_day")]
```

---

## Read Tables

| Table |
|-------|
| 10.120.0.34.analytics.dbo.vw_EmailRPT_Clicks |
| 10.120.0.34.analytics.dbo.vw_EmailRPT_MonthClientLetter |
| 10.120.0.34.analytics.dbo.vw_EmailRPT_daily |
| MNSQL5.NORTHLANDGROUP.COM.analytics.dbo.RPT_USBank_first_RPC |
| MNSQL5.NORTHLANDGROUP.COM.analytics.dbo.RPT_USBank_first_RPC_day |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.EmailRPT_Clicks | INSERT, TRUNCATE |
| client_analytics.dbo.EmailRPT_MonthClientLetter | INSERT, TRUNCATE |
| client_analytics.dbo.EmailRPT_daily | INSERT, TRUNCATE |
| CLIENT_ANALYTICS.dbo.client_USBank_firstRPC | INSERT, TRUNCATE |
| CLIENT_ANALYTICS.dbo.client_USBank_firstRPC_day | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
