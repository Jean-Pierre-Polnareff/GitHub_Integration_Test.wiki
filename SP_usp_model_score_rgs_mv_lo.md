# usp_model_score_rgs_mv_lo

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_rgs_mv_lo |

---

## Description

The procedure begins by fetching a serialized machine‑learning model from a dedicated table, using the model name that is passed in as an argument. Once the model binary is retrieved, it invokes the sp_execute_external_script feature to run an R script within the SQL Server environment. Inside the R script, the required libraries for gradient boosting and data manipulation are loaded. The data supplied by the caller—represented by the input query—is received as a dataset, from which a specific subset of columns is selected to serve as the predictor variables for scoring. The stored model is then deserialized back into an R object, and the predict function is applied to the matrix of predictor values to generate a score for each row. The resulting scores are combined with an identifier column that uniquely tags each record, and this combined set is returned to the caller as a result set with two columns: the predicted score and the identifier. The procedure thus encapsulates model retrieval, data preparation, scoring, and result return in a single callable routine.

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
    PROC["usp_model_score_rgs_mv_lo"]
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
