# usp_RPT_CFPB_excpt_resticted_called

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_CFPB_excpt_resticted_called |

---

## Description

The stored procedure identifies and records new instances where a customer who has been placed on a CFPB restriction list receives a phone call after the restriction date. It begins by determining the latest date for which exception data has already been stored, using that as a baseline to avoid reprocessing old records. Next, it gathers all customer records that have ever carried a CFPB‑related restriction status, pulling the earliest occurrence of each restriction from historical tables. From this set it isolates those customers who are currently restricted but have no prior restriction history, effectively flagging newly restricted accounts. The procedure then joins these customers with call‑fact records, counting calls that occur on or after both the stored baseline date and the individual restriction date. Finally, it inserts any previously unrecorded restriction‑call combinations into the reporting table, including the derived exception date and the count of calls for that day, ensuring that only fresh exceptions are added to the dataset. This process supports ongoing monitoring of compliance‑related calling activity.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @max_excpt_date | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_RPT_CFPB_excpt_resticted_called"]
    SRC1[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomerHistory")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimRestriction")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_CFPB_excpt_resticted_called")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerHistory |
| DW_MSTR_DM.dbo.DimRestriction |
| DW_MSTR_DM.dbo.FactCustomerCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_CFPB_excpt_resticted_called | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
