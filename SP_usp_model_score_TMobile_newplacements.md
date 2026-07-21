# usp_model_score_TMobile_newplacements

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_TMobile_newplacements |

---

## Description

This stored procedure processes new T‑Mobile placement records that have not yet been scored. It first checks for any rows in the source table where the processing date is missing. If such rows exist, the procedure creates reference tables that rank charge‑off reasons and credit‑class categories based on their recent payment conversion rates over the past ninety days. Each category is transformed using logarithmic scaling, normalized, and then divided into ten equal groups (deciles) to produce a relative risk level.  

Next, the procedure builds a temporary dataset of the unprocessed placements, enriching it with the previously computed charge‑off reason and credit‑class levels, and calculates the age of each account at list date and at charge‑off date.  

The enriched sample is then handed off to another scoring routine that populates a temporary score table. After scoring, the procedure assigns each record a score‑based decile group, stamps the current date as the processing date, and updates the original placement table with the generated score, score group, and processing timestamp. Finally, the procedure exits, leaving the source table ready for downstream consumption.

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
    PROC["usp_model_score_TMobile_newplacements"]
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
