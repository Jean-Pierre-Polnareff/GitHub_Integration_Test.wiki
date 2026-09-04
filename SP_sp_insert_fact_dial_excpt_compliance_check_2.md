# sp_insert_fact_dial_excpt_compliance_check_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_compliance_check_2 |

---

## Description

This stored procedure processes outbound call data to identify and record compliance exceptions for dialing practices. It begins by clearing yesterday's exception counts from a summary table. It then generates a date-specific matrix of source systems and exception types to prepare for counting. 

The procedure collects outbound calls from the last 31 days, enriching them with customer, employee, source system, and timezone details to calculate localized call times. It identifies restricted contact scenarios by finding the first occurrence of specific restriction types (like DNC, bankruptcy, or deceased) per customer and source system within the last week. 

Using this foundation, it detects eight distinct violation patterns: excessive daily call attempts (>3), prohibited calls after DNC or other restriction events (with 24-hour buffers), calls outside permitted hours (8am-9pm local time), and calls after customer cancellation. Each detected violation is logged with metadata including timestamps, contact details, and violation type.

Finally, it aggregates violation counts by date, source system, and exception type, ensuring only days with call activity are recorded. New violation records are added to a detailed fact table while avoiding duplicates. The output supports compliance monitoring by quantifying dialing rule breaches for reporting and operational oversight. 

Note: The procedure uses parameterized date ranges (defaulting to recent periods) and applies specific filters to exclude certain services, clients, and internal numbers from analysis. Timezone adjustments ensure hour-based rules respect local customer time. Execution maintains data integrity through transactional safeguards and deduplication checks.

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
    PROC["sp_insert_fact_dial_excpt_compliance_check_2"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.TimeZoneByState")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.build_first_ever_restricted_Calls")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.build_first_ever_restricted_DNC_Calls")]
    PROC --> TGT3[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT4[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |
| DW_MSTR_DM.dbo.TimeZoneByState |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.build_first_ever_restricted_Calls | INSERT |
| CLIENT_ANALYTICS.dbo.build_first_ever_restricted_DNC_Calls | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
