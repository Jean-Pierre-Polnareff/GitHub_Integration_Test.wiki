# sp_insert_fact_dial_excpt_compliance_check_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_compliance_check_1 |

---

## Description

The stored procedure [dbo].[sp_insert_fact_dial_excpt_compliance_check] processes outbound call data to identify and record compliance exceptions for telemarketing regulations. It begins by deleting existing exception count records for yesterday from the fact_dial_excpt_CRM_level_count table for specific exception types and source systems. It then creates a temporary Cartesian product table (#t) combining yesterday's date (or a provided end date), active source systems (1,2,3), and predefined exception IDs (14,15,16,17,18,19,20,21,32) where the exception applies to all clients.

Next, it builds a #calls table containing detailed outbound call information from the last 31 days, including customer, call timing, localization based on state timezone, and filtered to exclude certain services and client types. Using this data, it populates two history tables: build_first_ever_restricted_Calls (for first occurrences of specific restricted call results like Attorney Handling or Bankrupt) and build_first_ever_restricted_DNC_Calls (for first DNC occurrences), both limited to the last 7 days and ensuring no duplicate entries for the same customer, source system, and result.

The procedure then identifies exceptions by unioning multiple SELECT statements into a #exceptions table, each representing a different compliance rule: 
- Rule 14: More than 3 call attempts per day for a customer 
- Rules 15-19: Calls occurring after specific restricted events (DNC, Attorney Handling, Bankrupt, Deceased, Debtor Dispute) with a >24 hour gap 
- Rule 21: Calls made outside 8 AM-9 PM local customer time 
- Rule 32: Calls made after a customer's cancel date 

Finally, it inserts aggregated exception counts into fact_dial_excpt_CRM_level_count for yesterday (joining the #t Cartesian product with exception counts and total call counts, only inserting when calls occurred) and inserts new detailed exception records into fact_dial_excpt that aren't already present. The procedure ensures compliance tracking by detecting violations of calling frequency, timing, and post-restriction rules across different client segments and source systems.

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
    PROC["sp_insert_fact_dial_excpt_compliance_check_1"]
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
