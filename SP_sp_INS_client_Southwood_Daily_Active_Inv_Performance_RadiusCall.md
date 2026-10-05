# sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall |

---

## Description

The procedure begins by establishing a date window for the report, defaulting to yesterday’s data if no explicit dates are supplied. It then removes any existing report entries for the start date to ensure a clean slate for the new load. Next, it pulls a reference set of original account numbers from an external system to later enrich call records with the correct identifiers. 

A series of temporary tables are constructed to break down the work into manageable steps. First, a list of active customer accounts that meet the client‑specific criteria and have a list date on or before the end of the window is assembled, enriching each record with demographic and financial attributes such as state, initial balance, and derived age‑and‑balance categories. 

Using this account base, the procedure extracts call‑related events from a radius‑call feed, filtering to specific service types and ensuring the account number maps to a known original identifier. It then aggregates call metrics, separating voice calls, SMS deliveries, and various RPC (right‑party contact) outcomes by channel. 

Parallel streams gather letter, email, and payment activities, counting both total events and unique customers involved, while also summing monetary amounts where applicable. Each of these streams is indexed to facilitate efficient joins. 

Finally, all the intermediate result sets are combined on the common dimensions of date, source system, client, balance group, list age, and customer state. The combined data are aggregated to produce summed totals for accounts, balances, calls, RPCs, letters, emails, payments, and related unique counts, which are inserted into the target reporting table for downstream analysis and dashboard consumption. This end‑to‑end flow delivers a daily snapshot of inventory performance and outreach effectiveness for the specified client.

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
    PROC["sp_INS_client_Southwood_Daily_Active_Inv_Performance_RadiusCall"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.Radius_EmailReportData")] --> PROC
    SRC8[("SQLUser.ARACCOUNT")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Daily_RadiusCall")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.Radius_EmailReportData |
| SQLUser.ARACCOUNT |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_Southwood_Daily_RadiusCall | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
