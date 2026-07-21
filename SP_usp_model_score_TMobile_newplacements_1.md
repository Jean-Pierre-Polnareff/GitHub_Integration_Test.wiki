# usp_model_score_TMobile_newplacements_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_TMobile_newplacements_1 |

---

## Description

The stored procedure begins by checking whether there are any unprocessed TMobile placement records awaiting scoring. If such records exist, it proceeds to construct reference tables that rank chargeoff reasons and credit classes based on recent activity. Using data from the past ninety days, it calculates the number of accounts and the subset that received payments for each category, transforms these counts with logarithms, normalizes the payment‑to‑account ratio, and then assigns each category to one of ten tiers according to the normalized value.  

Next, the procedure extracts the day’s new placements—those without a processing date—and enriches them with the previously derived chargeoff‑reason and credit‑class tiers, also computing the account’s age at list date and at chargeoff.  

A temporary scoring table is cleared, and an external scoring routine is invoked to generate model scores for the enriched sample. The results are captured, scored again into decile groups, and stamped with the current processing date.  

Finally, the original placement table is updated, assigning each record its model score, score‑group designation, and processing timestamp, thereby marking the records as scored and ready for downstream use. The entire workflow runs only when there are pending records, ensuring efficient, incremental scoring of new TMobile placements.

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
    PROC["usp_model_score_TMobile_newplacements_1"]
    SRC1[("Client_Analytics.dbo.TMobile_RADSCR_File_Share")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.xgb_scores_tmobile")]
    PROC --> EXT1[["CLIENT_ANALYTICS.dbo.usp_model_score_tmobile"]]
```

---

## Read Tables

| Table |
|-------|
| Client_Analytics.dbo.TMobile_RADSCR_File_Share |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.xgb_scores_tmobile | INSERT, TRUNCATE |

---

## Called Procedures

| Procedure |
|-----------|
| CLIENT_ANALYTICS.dbo.usp_model_score_tmobile |

---

## Point of Contact

analytics@radiusgs.com
