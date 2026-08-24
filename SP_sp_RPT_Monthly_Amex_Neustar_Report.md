# sp_RPT_Monthly_Amex_Neustar_Report

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Monthly_Amex_Neustar_Report |

---

## Description

The procedure generates a monthly Amex‑Neustar report by first establishing the date range for the preceding calendar month. It then extracts phone‑level data from the RadiusPhone and DimCustomer tables, enriching it with Neustar scores, phone type, collectability scores, and portfolio/site mappings. Parallel to this, it pulls call‑attempt details from RadiusCall and FactCustomerCall for the same period, filtering for the Veldos client and excluding certain SMS outcomes. These two datasets are joined on phone number and customer identifier, and additional flags are derived to identify successful right‑party contacts (RPC) and wrong‑party contacts (WPC) based on call result codes. The procedure adjusts Neustar scores for a control subset of records and normalizes site values, replacing nulls with ‘Unmapped’. 

After preparing the enriched temporary table, it removes any existing summary rows that match the calculated month‑to‑date range from two target tables in the CLIENT_ANALYTICS schema. It then inserts aggregated statistics into the first summary table, grouping by Neustar score, portfolio, phone activity, phone type, contactability, balance, segment, and frequency, and includes counts of attempts, unique phones, RPC/WPC occurrences, and balance‑range classifications. Finally, it populates a second summary table with active‑account phone‑inventory metrics, again grouped by similar dimensions, providing a count of phones per segment and balance range. The overall effect is a refreshed, month‑specific snapshot of Amex Neustar scoring and call‑activity performance for reporting purposes.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @start_dt | DATETIME |
| @end_dt | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_RPT_Monthly_Amex_Neustar_Report"]
    SRC1[("CLIENT_ANALYTICS.dbo.Amex_Neustar_PhoneActivity-Contactability")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.Amex_Neustar_PortFolios_Site_Mapping")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.Amex_Neustar_result")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC5[("dw_mstr_dm.dbo.DimCustomer")] --> PROC
    SRC6[("dw_mstr_dm.dbo.RadiusCall")] --> PROC
    SRC7[("dw_mstr_dm.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Amex_Neustar_Summarized")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.Amex_Neustar_Active_Account_Phone_Inventory_Summarized")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.Amex_Neustar_PhoneActivity-Contactability |
| CLIENT_ANALYTICS.dbo.Amex_Neustar_PortFolios_Site_Mapping |
| CLIENT_ANALYTICS.dbo.Amex_Neustar_result |
| DW_MSTR_DM.dbo.FactCustomerCall |
| dw_mstr_dm.dbo.DimCustomer |
| dw_mstr_dm.dbo.RadiusCall |
| dw_mstr_dm.dbo.RadiusPhone |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Amex_Neustar_Summarized | DELETE, INSERT |
| CLIENT_ANALYTICS.dbo.Amex_Neustar_Active_Account_Phone_Inventory_Summarized | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
