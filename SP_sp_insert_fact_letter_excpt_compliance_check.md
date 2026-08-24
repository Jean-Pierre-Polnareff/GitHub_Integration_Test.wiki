# sp_insert_fact_letter_excpt_compliance_check

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_letter_excpt_compliance_check |

---

## Description

The stored procedure [dbo].[sp_insert_fact_letter_excpt_compliance_check] processes data to identify and record compliance exceptions related to letter sending activities. It begins by clearing existing records for the previous day from the aggregate table [fact_letter_excpt_CRM_level_count] for a specific exception type (ltr_expt_id=1) and source systems (1,2). 

The procedure then constructs a temporary Cartesian product table (#t) containing the target date (defaulting to yesterday if @end is null), the two source systems, and the exception type. It proceeds to identify relevant customer interactions through multiple temporary table stages. First, it gathers call records meeting specific criteria (RPC or left message calls, excluding HTI service) within a defined time window. These calls are joined with customer and dimension data to enrich with client details, filtered by list date and excluding certain client identifiers.

Next, it determines the earliest qualifying call date for each customer. From these initial calls, it filters out cases where the customer achieved paid-in-full (PIF) or settled-in-full (SIF) status within five days. The remaining records are checked for IDL letter dispatch within five days of the first call, flagging exceptions where no letter was sent or it was sent too late, while excluding predefined test customer IDs.

Finally, the procedure aggregates the count of these exceptions by date, source system, and exception type (only for dates with call activity) into [fact_letter_excpt_CRM_level_count]. It simultaneously inserts the detailed exception records (including customer, call, and letter specifics) into [fact_Letter_excpt] for granular analysis. The entire workflow relies on temporary tables and set-based operations to efficiently process compliance logic.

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
    PROC["sp_insert_fact_letter_excpt_compliance_check"]
    SRC1[("CLIENT_ANALYTICS.dbo.dim_letter_excpt")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC8[("dw_mstr_dm.dbo.DimSourceSystem")] --> PROC
    SRC9[("dw_mstr_dm.dbo.dimcustomer")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_letter_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_Letter_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.dim_letter_excpt |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |
| dw_mstr_dm.dbo.DimSourceSystem |
| dw_mstr_dm.dbo.dimcustomer |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_letter_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_Letter_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
