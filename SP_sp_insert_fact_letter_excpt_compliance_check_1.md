# sp_insert_fact_letter_excpt_compliance_check_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_letter_excpt_compliance_check_1 |

---

## Description

The procedure prepares and loads exception data related to customer contact attempts and subsequent letter outreach. It first determines a date window based on supplied parameters or defaults, then pulls a set of customer call records falling within that window. From those calls it isolates active customers, excludes deactivated or specific client groups, and builds a history of prior contacts to identify the first meaningful interaction (either a right‑party contact or a left‑message event) for each customer.  

Using that first‑contact point, the procedure retrieves the earliest outbound or inbound call details, captures associated dial‑result information, and joins it with letter‑mail data to see whether an IDN‑type letter was sent after the call. It then creates exception rows for three timing thresholds (greater than three, five, and eight days) where no qualifying letter was sent, while also filtering out cases where a letter arrived too early, the contact was inbound and merely listened to, or the result indicates an operator‑transfer voicemail scenario.  

After cleansing the exception set, the procedure aggregates the counts by date, source system, and exception type, inserting zero‑filled counts where no calls occurred, and finally writes the detailed exception records to a fact table for downstream reporting and analysis. Throughout, temporary tables are used to stage intermediate results and are dropped before completion.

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
    PROC["sp_insert_fact_letter_excpt_compliance_check_1"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDialerResult")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimLetterType")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.LetterResultCodeExceptions")] --> PROC
    SRC9[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Amex_ClientCodes_LookupTable")] --> PROC
    SRC10[("dw_mstr_dm.dbo.DimClient")] --> PROC
    SRC11[("dw_mstr_dm.dbo.DimCustomer")] --> PROC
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
