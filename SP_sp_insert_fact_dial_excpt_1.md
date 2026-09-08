# sp_insert_fact_dial_excpt_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_1 |

---

## Description

The stored procedure `sp_insert_fact_dial_excpt` identifies and records dialer exceptions based on specific calling frequency rules for various states and conditions. It processes outbound call data from the last 31 days to detect violations of predefined thresholds, such as maximum call attempts within sliding time windows or weekly limits.

The procedure begins by clearing existing exception counts for the target date (defaulting to yesterday) from a summary table. It then generates a cartesian product of valid exception IDs and source systems to ensure all combinations are considered for counting, even when no exceptions occur.

Next, it builds a detailed call dataset by joining fact and dimension tables, enriching records with geographic, temporal, and call-specific attributes. This includes determining customer state from ZIP codes, classifying phone types, identifying contacts, and applying suppression flags for certain client/service combinations (e.g., Veldos-related exclusions for NY/WA/MA).

Using this dataset, it calculates sequential call rankings per customer and state/phone-type combinations. These rankings help identify patterns where call frequencies exceed allowed thresholds (e.g., 2 calls in 7 days for MA, 3 calls in 7 days for WA). Exception records are created by comparing current calls against historical calls within the defined windows.

Finally, the procedure aggregates exception counts by date, source system, and exception type, inserting these counts into a summary table only when call volume exists for the period. It also inserts individual exception records into a detailed fact table, avoiding duplicates. The logic incorporates multiple business rules for different regions and call types, with specific exclusions for certain clients and services to ensure accurate compliance monitoring.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @end | DATETIME |
| @model_id | INT |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_1"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.PhonePositions")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.PhonePositions |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
