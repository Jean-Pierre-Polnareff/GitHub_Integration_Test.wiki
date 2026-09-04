# sp_insert_fact_letter_excpt_compliance_check_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_letter_excpt_compliance_check_2 |

---

## Description

The procedure begins by establishing a date window for processing, adjusting the start date based on the most recent contact date when not supplied and defaulting the end date to yesterday. It then removes any existing rows for the specified exception types within that window from two analytics tables.  

A series of temporary tables are built to isolate relevant customer and call information. First, it extracts a list of first‑party Amex clients to be excluded. Next, it gathers customers who have ever been contacted, filters out deactivated or specific client codes, and determines each customer’s earliest call that resulted in a connection or RPC. Using that earliest call, it joins call detail, dialer result, and letter result code tables to capture the direction, result descriptors, and associated metadata.  

Another temporary table captures the earliest date an IDN‑type letter was mailed to each customer. The procedure then removes any customer whose IDN letter or IDL date occurred on or before their first connected call, ensuring only contacts that preceded any letter activity remain.  

Three sets of exception records are inserted into a temporary exceptions table, each corresponding to a different exception identifier (1, 3, 4) and based on varying thresholds of days between the first connected call and subsequent letter or IDL dates. Additional filtering removes records where the letter was sent before the call, where the gap is too short, where the call was inbound and listened to, or where the dialer result indicates an operator transfer for voicemail.  

Finally, the procedure aggregates the exception counts by date, source system, and exception type, inserting summary rows into a fact table for CRM‑level counts, and inserts the detailed exception rows into a customer‑level fact table, tagging each with the current insert timestamp. This populates the reporting marts with the latest compliance‑check exceptions for downstream analysis.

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
    PROC["sp_insert_fact_letter_excpt_compliance_check_2"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDialerResult")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimLetterType")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.LetterResultCodeExceptions")] --> PROC
    SRC9[("DW_STAGING.dbo.FCC_FirstEverContact_Lookup")] --> PROC
    SRC10[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Amex_ClientCodes_LookupTable")] --> PROC
    SRC11[("dw_mstr_dm.dbo.DimClient")] --> PROC
    SRC12[("dw_mstr_dm.dbo.DimCustomer")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_letter_excpt_CRM_level_count")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_Letter_excpt")]
    PROC --> EXT1[["dbo.sp_insert_fact_letter_excpt_compliance_check"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimDialerResult |
| DW_MSTR_DM.dbo.DimLetterType |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.LetterResultCodeExceptions |
| DW_STAGING.dbo.FCC_FirstEverContact_Lookup |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Amex_ClientCodes_LookupTable |
| dw_mstr_dm.dbo.DimClient |
| dw_mstr_dm.dbo.DimCustomer |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_letter_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_Letter_excpt | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| [dbo.sp_insert_fact_letter_excpt_compliance_check](SP_sp_insert_fact_letter_excpt_compliance_check) |

---

## Point of Contact

analytics@radiusgs.com
