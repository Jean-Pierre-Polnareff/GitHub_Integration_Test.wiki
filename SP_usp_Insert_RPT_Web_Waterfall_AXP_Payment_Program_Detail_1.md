# usp_Insert_RPT_Web_Waterfall_AXP_Payment_Program_Detail_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_Web_Waterfall_AXP_Payment_Program_Detail_1 |

---

## Description

The stored procedure extracts and transforms web‑waterfall metrics related to the American Express payment program from a source staging table and loads the results into a reporting table. It begins by identifying sessions that contain a program enrollment flag and creates a temporary set of records marked as “Enrolled” with a specific order value. The procedure then applies date‑based logic to replace legacy program identifiers (Apollo and Oasis) with their current equivalents (Reinstatement and NCO) for records captured after a certain cutoff date. Next, it builds another temporary set for the earliest program‑offer interaction per session, labeling these rows as “Viewed” and similarly updating the offer‑level program flags and descriptions for the same date range. These two datasets are combined, and the offer‑level flags are unpivoted to produce one row per program type per session, adding an occurrence indicator and a descriptive program type. The procedure enriches the combined data with customer balance information by joining to a dimension table on the appropriate keys. Finally, it truncates the target reporting table and inserts the final, cleaned dataset, making the table ready for downstream analysis and reporting on AXP payment program activity.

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
    PROC["usp_Insert_RPT_Web_Waterfall_AXP_Payment_Program_Detail_1"]
    SRC1[("---CLIENT_ANALYTICS.dbo.RPT_payment_detail")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("Client_Analytics.dbo.RPT_Web_Waterfall_AXP_Payment_Program_Detail")]
```

---

## Read Tables

| Table |
|-------|
| ---CLIENT_ANALYTICS.dbo.RPT_payment_detail |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| Client_Analytics.dbo.RPT_Web_Waterfall_AXP_Payment_Program_Detail | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
