# usp_model_score_att

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_att |

---

## Description

The stored procedure creates a reusable routine for scoring data with a pre‑trained XGBoost model that is persisted in the database. When invoked, it first receives an identifier that points to a specific model stored in a model table and a query that defines the data to be scored. The procedure fetches the binary representation of the selected model from the table. It then hands that model and the result set produced by the supplied query to an external R execution engine. Inside the R script the incoming data is prepared by selecting a predefined group of predictor columns, converting them to a matrix, and feeding them to the deserialized model to generate predicted scores. The script assembles the predictions together with a key field that uniquely identifies each row, returning both as a result set. Finally, the procedure defines the shape of the output, indicating that two numeric columns—one for the score and one for the key identifier—will be returned to the caller. This encapsulation allows users to obtain model scores for arbitrary datasets simply by supplying the model name and a query that provides the required input features.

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
    PROC["usp_model_score_att"]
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
