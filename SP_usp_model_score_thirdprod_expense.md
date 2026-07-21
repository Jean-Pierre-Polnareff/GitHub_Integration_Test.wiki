# usp_model_score_thirdprod_expense

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_thirdprod_expense |

---

## Description

The procedure begins by locating a stored model whose name matches the value supplied by the caller. It pulls the binary representation of that model from a dedicated table in the CLIENT_ANALYTICS database. With the model in hand, it invokes the sp_execute_external_script mechanism to run an R script. The script loads the xgboost, dplyr and Matrix packages, then receives a dataset that is produced by executing the query string passed in as an argument. From that dataset it extracts a specific set of predictor columns related to account age, prior product holdings and geographic state. The binary model is deserialized, converted to an R object, and used to generate predictions for each row of the predictor matrix. The resulting predictions are assembled into a data frame together with a key customer identifier taken from the original input. Finally, the procedure returns two columns – the predicted score and the key customer identifier – as the output result set.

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
    PROC["usp_model_score_thirdprod_expense"]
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
