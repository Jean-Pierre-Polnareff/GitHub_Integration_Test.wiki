# usp_model_score_rgs_mv_paidamt

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_rgs_mv_paidamt |

---

## Description

This stored procedure retrieves a pre‑trained machine‑learning model from a database table, then executes an external R script to generate predictions for a supplied dataset. First, it looks up the model binary associated with the given model name and stores it in a variable. Next, it invokes sp_execute_external_script with the R language, passing the dataset obtained from the input query as the input data set. Inside the R script, the necessary libraries are loaded, the input data frame is filtered to a specific set of columns that represent features used by the model, and the stored model is deserialized. The model is then applied to the feature matrix to produce prediction scores, which are combined with a key identifier from the original data and returned as a result set. The procedure defines the expected output format, specifying two numeric columns representing the predicted amount and the associated key. Ultimately, the routine enables scoring of new records using a persisted model without leaving the SQL Server environment.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @model | VARCHAR(100) | INPUT |
| @q | NVARCHAR(MAX) | INPUT |

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @rx_model | VARBINARY(MAX) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_model_score_rgs_mv_paidamt"]
    SRC1[("CLIENT_ANALYTICS.dbo.xgb_models")] --> PROC
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.xgb_models |

---

## Write Tables

_No write tables._

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
