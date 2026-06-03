# usp_18_SQL_Collection_Effectiveness_Veldos_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_18_SQL_Collection_Effectiveness_Veldos_2 |

---

## Description

The stored procedure analyzes call center data to evaluate agent effectiveness and consumer behavior patterns during collection calls. It processes call events and transcripts within a specific timeframe to generate two key reports: one focusing on agent efforts and another on consumer profiles. 

The procedure begins by determining the reporting period (end of month) based on either a provided execution date or the current date. It then extracts relevant customer identifiers from a dimension table for AMEX Latitude clients. 

Next, it identifies calls meeting specific criteria: those with result codes indicating Right Party Contact (RPC) or Promise to Pay (PTP) events, filtered to exclude calls handled by automated systems (message machine). It further isolates calls where consumer behavior profiles (Pitcher, Promiser, Controller, Avoider) and agent effort indicators were detected during the call.

For agent effort analysis, the procedure calculates:
- Time elapsed between consumer behavior detection and agent effort initiation
- Word counts for both agents and consumers during this interval
- Counts of open and closed questions asked by agents in this interval
- Categorization of the time difference into predefined ranges

For consumer profile analysis, it calculates:
- Word counts and question counts occurring after consumer behavior detection
- Similar agent/consumer word splits and question types in this post-detection period

The results are aggregated into temporary tables, combined with call metadata (agent ID, call timing, payment status, etc.), and inserted into two final reporting tables after clearing prior data for the same period. 

Finally, the procedure generates a summary email containing the total counts of calls processed for both analyses, sent to designated business stakeholders to confirm execution and provide volume metrics for the collection effectiveness update. The entire workflow ensures periodic, automated assessment of how agents respond to identified consumer behaviors during collection interactions.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @mail_to | VARCHAR(1500) | INPUT |
| @mail_cc | VARCHAR(1500) | INPUT |
| @exec_date | DATETIME | INPUT |

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @prefix_subject | AS |
| @End_Month | DATETIME |
| @Call_date | DATETIME |
| @totcnt | VARCHAR |
| @totcnt1 | VARCHAR |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_18_SQL_Collection_Effectiveness_Veldos_2"]
    SRC1[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC2[("Speech_Analytics.dbo.cm_connattr")] --> PROC
    SRC3[("dbo.CM_CALLEXPORT")] --> PROC
    SRC4[("dbo.CM_EVNTSAPI")] --> PROC
    SRC5[("dbo.CM_TRANSAPI")] --> PROC
    PROC --> TGT1[("dbo.CM_AMEFFREPFNL")]
    PROC --> TGT2[("dbo.CM_CNSPROREPFNL")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimCustomer |
| Speech_Analytics.dbo.cm_connattr |
| dbo.CM_CALLEXPORT |
| dbo.CM_EVNTSAPI |
| dbo.CM_TRANSAPI |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| dbo.CM_AMEFFREPFNL | DELETE, INSERT |
| dbo.CM_CNSPROREPFNL | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
