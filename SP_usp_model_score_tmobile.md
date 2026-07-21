# usp_model_score_tmobile

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_tmobile |

---

## Description

The stored procedure retrieves a serialized machine‑learning model from a database table using a supplied model name. It then invokes the sp_execute_external_script feature to run an R script within SQL Server. Inside the R environment, the script loads the xgboost, dplyr, and Matrix libraries, and receives a dataset that is produced by executing the supplied query string. The script selects specific columns from this dataset—those related to account age at charge‑off, account age at list date, initial balance, charge‑off reason level, and credit class level—to form a feature matrix. The previously fetched model is deserialized, and predictions are generated for each row of the feature matrix using the model’s predict function. The resulting scores are combined with the account identifiers from the original input data into a data frame. Finally, the procedure returns a result set containing two columns: the predicted score and the corresponding account identifier, allowing callers to obtain model‑scored outcomes directly from T‑SQL.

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
    PROC["usp_model_score_tmobile"]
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
