# usp_RPT_SMS_Threshold_Excpt

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_SMS_Threshold_Excpt |

---

## Description

The procedure begins by identifying the most recent date already recorded in the reporting table, which establishes a lower bound for data extraction. It then pulls all SMS‑related call records from the operational call table that satisfy a fixed start‑date filter and the newly determined date boundary. These raw SMS rows are enriched with client, source‑system and client‑stream details by joining to dimension tables, and unnecessary client streams are excluded.  

A temporary working set is created where each SMS is assigned a sequential rank and row number per customer and phone number, while also capturing the timestamp of the previous SMS and the interval (in days) between successive messages. Indexes are added to improve the performance of subsequent joins and filtering.  

The core logic joins this working set to a threshold‑definition table that specifies, for each service, the maximum allowed attempt count and the maximum permissible interval between attempts. Using the previously computed ranks and intervals, the procedure flags records that exceed either the interval limit or the attempt limit, and additionally marks those that exactly reach the attempt limit.  

Finally, all flagged records—including the source system, customer and client identifiers, phone number, service details, timestamps, rank, interval, and the calculated exception flags—are inserted into the reporting table for downstream analysis and alerting. The operation concludes with the session‑scoped temporary objects being automatically cleaned up.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @max_date | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_RPT_SMS_Threshold_Excpt"]
    SRC1[("DW_MSTR_DM.dbo.DimAttemptThresholds")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_SMS_Threshold_Excpt")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimAttemptThresholds |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_SMS_Threshold_Excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
