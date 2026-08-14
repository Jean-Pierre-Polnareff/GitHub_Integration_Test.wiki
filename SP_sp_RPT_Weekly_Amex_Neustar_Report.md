# sp_RPT_Weekly_Amex_Neustar_Report

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_RPT_Weekly_Amex_Neustar_Report |

---

## Description

The procedure generates a weekly Amex‑Neustar report by first establishing a date window that captures the most recent Friday‑based week. It then extracts phone‑level data from the RadiusPhone and DimCustomer tables, enriching it with Neustar scores, phone type, collectability indicators, and portfolio‑site mappings. Separately, it pulls call attempt records for the same window, linking them to the phone data to flag successful contacts (RPC) and wrong‑number outcomes (WPC). Using these sources, it builds several temporary tables that index key fields for efficient lookup and applies a control‑group flag based on a substring of the consumer identifier.

Next, the procedure refreshes two reporting tables. It first removes any existing rows that match the calculated date range, then inserts aggregated summaries. The first summary groups phones by Neustar score, phone activity, type, balance bands, and segment (Recovery, RLK series, AXP Legal, or Unknown), counting attempts, distinct scored phones, and unique RPC/WPC events. The second summary focuses on active‑account phone inventory, providing counts of phones by activity, type, collectability score, Neustar score, portfolio, balance band, and segment. Throughout, the procedure uses temporary tables and indexes to optimize joins and filtering, ensuring the final inserts reflect the latest weekly activity while preserving historical data for other periods. The overall purpose is to populate the Amex‑Neustar reporting tables with a consistent, weekly snapshot of scored phone performance and inventory for downstream analysis.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @start_dt | DATETIME |
| @end_dt | DATETIME |
| @fri | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_RPT_Weekly_Amex_Neustar_Report"]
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
