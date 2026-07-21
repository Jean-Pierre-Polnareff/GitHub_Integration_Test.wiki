# usp_model_score_att_oos

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_model_score_att_oos |

---

## Description

The procedure is designed to generate out‑of‑sample scores for a stored predictive model. It begins by locating the binary representation of a model identified by the supplied name within a dedicated model catalog table. Once the model is retrieved, the procedure invokes an external R execution environment, passing in a data set produced from a user‑provided query. Inside the R script, necessary libraries for gradient‑boosted trees and data manipulation are loaded. The incoming data set is treated as the test set, and a predefined collection of predictor fields is extracted to form the feature matrix. The deserialized model is then applied to this matrix to obtain predicted values. These predictions are assembled into a result set that pairs each score with a unique key identifier from the original data, allowing the scores to be traced back to individual records. Finally, the procedure returns the score and key columns as output, enabling downstream consumption of the model’s predictions without exposing the internal scoring logic. This encapsulation facilitates reusable model scoring across various data sources while keeping the model artefact and scoring routine centrally managed.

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
    PROC["usp_model_score_att_oos"]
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
