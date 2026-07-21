# usp_RPT_fact_letter_idn_excpt

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_fact_letter_idn_excpt |

---

## Description

The procedure builds a set of temporary tables to identify letters of interest—specifically those whose type begins with 'IDN' or 'EM'—that were mailed within the last 50 days. It enriches each letter with customer and client details, determines whether the letter was delivered as paper or email by checking an external email‑guidance table, and adds a standardized request date derived from the letter’s file date.

Next, the procedure orders the resulting letters per customer by request date and uses window functions to look ahead to the subsequent letter for the same customer, capturing the next letter’s type, date, and key. This enables the logic to pair each letter with its immediate successor.

Finally, the procedure inserts rows into a target fact table when the current letter is of type 'IDN' and the following letter is of type 'EM' occurring no more than 50 days later. For each qualifying pair, it populates fields such as the customer identifier, account name, balances, state, source system information, the IDN‑letter date (or the customer’s IDL date when missing), the identifier and date of the subsequent email letter, and the calculated interval in days between the two letters. The overall effect is to capture instances where an IDN letter is promptly followed by an email communication within a defined window, storing the relevant contextual data for downstream reporting.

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
    PROC["usp_RPT_fact_letter_idn_excpt"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_email_guid")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimLetterType")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.fact_letter_idn_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_email_guid |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimLetterType |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerLetter |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.fact_letter_idn_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
