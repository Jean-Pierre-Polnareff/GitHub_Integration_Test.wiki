# sp_insert_fact_dial_excpt_client_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_client_1 |

---

## Description

The stored procedure `[dbo].[sp_insert_fact_dial_excpt_client]` identifies and inserts dialer exceptions for American Express (Amex) new rules into the `fact_dial_excpt` table. It processes outbound call data for a specified date range (defaulting to the last 31 days) to detect violations of specific dialing restrictions. The procedure begins by clearing prior exception counts for the target date in a summary table. It then constructs a Cartesian product of valid exception IDs and source systems to ensure zero counts are recorded where applicable.

Core logic involves multiple temporary tables:  
- `#temp_fcc` filters outbound customer calls from the fact table.  
- `#temp_rc` retrieves relevant call outcomes from the RadiusCall table, excluding SMS-related results and filtering for the 'Veldos' client.  
- `#calls` enriches call data with customer, employee, date, and geographic details (state/zip codes for NV, CT, DC), while calculating lagged values to detect patterns like previous RPCs, left messages, or call frequency thresholds.  

The procedure identifies first-time wrong-party calls (WPCs) to build a lifetime suppression list, then removes authorized numbers from this list. Exception detection covers ten distinct rules:  
1-3: Post-RPC, post-left message, and post-WPC call attempts (0 allowed).  
4-5: Calls to Nevada via area code or ZIP code.  
6-7: Calls to Connecticut via area code or ZIP code.  
8: ≥4 calls/day to the same phone number.  
9: ≥9 calls/day to the same account.  
10: Calls to Washington D.C. with specific frequency/RPC conditions.  

Each rule inserts violating calls into `#exceptions` with metadata (timestamp, IDs, call details). The procedure then:  
1. Aggregates exception counts per day/source system/exception ID, joining with the Cartesian product to include zero counts, and inserts into a CRM-level count table (only if calls occurred that day).  
2. Inserts detailed exception records into the main fact table, avoiding duplicates by checking against existing entries.  

Overall, the automates compliance monitoring by flagging calls that violate Amex-specific dialing restrictions, supporting regulatory adherence and operational adjustments. The output feeds reporting and alerting systems for exception tracking.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @end | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_client_1"]
    SRC1[("CLIENT_ANALYTICS.dbo.AreaCodes")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.dim_dial_excpt")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC4[("CLIENT_ANALYTICS.dbo.zipcodes")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    SRC13[("dw_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Build_Amex_3P_First_Ever_WPC_Calls")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count")]
    PROC --> TGT3[("CLIENT_ANALYTICS.dbo.fact_dial_excpt")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.AreaCodes |
| CLIENT_ANALYTICS.dbo.dim_dial_excpt |
| CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable |
| CLIENT_ANALYTICS.dbo.zipcodes |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.RadiusPhone |
| dw_MSTR_DM.dbo.RadiusPhone |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Build_Amex_3P_First_Ever_WPC_Calls | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt_CRM_level_count | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_excpt | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
