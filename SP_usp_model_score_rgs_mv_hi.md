# usp_model_score_rgs_mv_hi

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_rgs_mv_hi |

---

## Description

This stored procedure encapsulates a scoring workflow that retrieves a pre‑trained predictive model from a database, applies it to user‑supplied data, and returns the resulting predictions together with a unique identifier for each record. The procedure first fetches the serialized model binary associated with the supplied model name from a dedicated table. It then invokes the SQL Server external script execution feature to run an R script within the database engine. Inside the R environment, the necessary libraries for gradient‑boosted trees and data manipulation are loaded. The input data set, passed as a query result, is transformed into a feature matrix containing the variables required by the model. The deserialized model is used to generate predictions on this matrix, which are then combined with the identifier column from the original input to form an output table. Finally, the procedure returns two columns—a continuous score representing the model’s prediction and the corresponding identifier—to the caller, allowing downstream processes to consume the scored results directly. This approach enables in‑database model inference without moving data out of the server, leveraging R’s predictive capabilities while keeping the scoring logic encapsulated within a reusable procedure.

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
    PROC["usp_model_score_rgs_mv_hi"]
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
