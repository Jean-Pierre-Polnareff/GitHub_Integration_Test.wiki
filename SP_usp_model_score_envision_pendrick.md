# usp_model_score_envision_pendrick

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_envision_pendrick |

---

## Description

The stored procedure loads model binary from table, runs R script via sp_execute_external_script, loads libraries, extracts columns from input dataset, deserializes model, predicts, creates output with prediction and key customer, returns result sets.

Make sure not to mention variable names. Avoid "rx_model". Use "the serialized model". Avoid "@". We'll not use @.

Let's draft ~200 wordsCode Analysis:
This stored procedure retrieves a pre‑trained machine‑learning model stored as a binary object in a designated table, using a supplied model identifier to locate the correct record. It then invokes the sp_execute_external_script feature to run an R script within the SQL Server environment. The R script loads the necessary libraries for gradient boosting and data manipulation, receives a dataset supplied by the caller via a dynamic SQL query, and selects a specific set of predictor variables from that data. The procedure deserializes the retrieved model object, applies it to the prepared predictor matrix to generate predicted scores, and combines those scores with a key customer identifier from the original input. Finally, the procedure returns a result set containing two columns: the predicted score and the associated key customer identifier, allowing the caller to consume the scoring output directly from the T‑SQL execution context. This approach enables on‑demand model scoring without moving data out of the database, leveraging R’s predictive capabilities while keeping the workflow encapsulated within a single procedural call.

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
    PROC["usp_model_score_envision_pendrick"]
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
