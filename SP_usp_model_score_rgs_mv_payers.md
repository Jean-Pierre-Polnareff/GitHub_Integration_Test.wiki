# usp_model_score_rgs_mv_payers

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_rgs_mv_payers |

---

## Description

This stored procedure retrieves a pre‑trained machine‑learning model stored as binary data in a database table, using a supplied model identifier to locate the correct record. It then invokes the sp_execute_external_script feature to run an R script within SQL Server. The R script loads the necessary libraries, deserializes the retrieved model, and applies it to a dataset that is passed in as a parameter. Within the R environment, the script extracts a predefined set of predictor variables from the input data, converts them to a matrix, and generates predictions using the model. The predictions are combined with a unique identifier column from the input and returned as a result set. The procedure defines the shape of the output, specifying that it will contain two numeric columns: the predicted score and the associated identifier. Overall, the routine enables dynamic scoring of new data by leveraging models kept in the database, without requiring the model to be re‑trained or moved outside the SQL environment.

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
    PROC["usp_model_score_rgs_mv_payers"]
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
