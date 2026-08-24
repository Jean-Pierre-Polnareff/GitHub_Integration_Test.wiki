# sp_insert_RPT_client_Amex_digital_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_client_Amex_digital_1 |

---

## Description

The stored procedure processes and inserts daily digital marketing and payment metrics for American Express (AXP) clients into a reporting table. It begins by setting the report date to either the provided replay date or yesterday's date. It then extracts and stages reference data from various Amex-related tables, including decile rankings, client codes, RTW status indicators, and letter/SMS/email lookup tables, into temporary tables for efficient joining.

Next, the procedure calculates multiple metric categories by aggregating data from source systems:
- Inventory metrics (active accounts, balances, RTW/RTE status) from customer dimensions
- Email metrics (sends, opens, clicks, bounces) from third-party and first-party sources
- SMS metrics (message sends, unique recipients) from call systems and first-party requests
- Letter metrics (physical mail sends) from fact tables and letter request logs
- Call metrics (inbound/outbound volume, RPCs) from call fact tables
- Payment metrics (payer counts, amounts by channel) linking payments to prior RPC calls
- Web metrics (login attempts, successful logins, payment conversions) from web tracking data

These metrics are combined using a master list of dimension combinations (date, client segment, placement, etc.) to ensure complete coverage. The procedure first clears existing data for the report date to support replays, then inserts the newly calculated metrics. Finally, it updates web payment metrics for the prior seven days to account for payment processing lag, ensuring recent web-driven payments are accurately reflected. The entire operation runs within a transactional framework with proper locking hints to minimize contention on source systems. Permissions are granted to specific AD groups for execution and definition viewing upon completion.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @rpt_dt | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_RPT_client_Amex_digital_1"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomerEmail")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    SRC11[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Amex_ClientCodes_LookupTable")] --> PROC
    SRC12[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_AccountMiscData")] --> PROC
    SRC13[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.AMEX_EMailLetterType_Lookup")] --> PROC
    SRC14[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.AMEX_ICollectLetterType_Lookup")] --> PROC
    SRC15[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.AMEX_Latitude_Status_Lookup")] --> PROC
    SRC16[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.Amex_ClientCodes_LookupTable")] --> PROC
    SRC17[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.Custom_AMEX_EMail_Letter_Request")] --> PROC
    SRC18[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.First_Party_Letter_Data")] --> PROC
    SRC19[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.HC_ICollect_Letter_Data")] --> PROC
    SRC20[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.LetterRequest")] --> PROC
    SRC21[("HVDB02.CORPGLBDOM.LOCAL.amex.dbo.SMS_Phone_Request")] --> PROC
    SRC22[("dw_mstr_dm.dbo.Radius_EmailReportData")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_client_Amex_digital")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerEmail |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.RadiusCall |
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Amex_ClientCodes_LookupTable |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_AccountMiscData |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.AMEX_EMailLetterType_Lookup |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.AMEX_ICollectLetterType_Lookup |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.AMEX_Latitude_Status_Lookup |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.Amex_ClientCodes_LookupTable |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.Custom_AMEX_EMail_Letter_Request |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.First_Party_Letter_Data |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.HC_ICollect_Letter_Data |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.LetterRequest |
| HVDB02.CORPGLBDOM.LOCAL.amex.dbo.SMS_Phone_Request |
| dw_mstr_dm.dbo.Radius_EmailReportData |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_client_Amex_digital | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
