# sp_insert_RPT_client_Amex_digital

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_RPT_client_Amex_digital |

---

## Description

The stored procedure `sp_insert_RPT_client_Amex_digital` processes and inserts daily digital metrics for American Express (AXP) clients into a reporting table. It begins by setting an optional replay date parameter, defaulting to yesterday if not provided. The procedure then extracts and stages data from multiple source systems into temporary tables, including account deciles, client codes, status flags, SMS requests, letter data, email requests, treatments, and letter type lookups. 

Next, it calculates key metrics across several categories: 
- **Inventory**: Active accounts, RTW (Right Party Contact) status, and RTE (Right Touch Email) eligibility with monetary values.
- **Email**: Sent, bounced, opened, clicked, spam-marked, and opt-out counts from third-party and first-party sources.
- **SMS**: Sent messages and unique accounts contacted via third-party and first-party channels.
- **Letters**: Sent letters and unique accounts from fact tables and first-party letter data.
- **Calls**: Inbound/outbound calls, RPCs (Right Party Contacts), and breakdown by service type (email, SMS, letters, other).
- **Payments**: Payers and payment amounts linked to the first RPC call, segmented by inbound/outbound and service type.
- **Web**: Login attempts, successful logins, offer selections, plan setups, unique payers, and payment amounts over the last 7 days to account for attribution lag.

The procedure then creates a master list of unique client-dimension combinations from all metric tables. It clears existing data for the target date in the reporting table to handle replays, then inserts the combined metrics by joining the master list with each metric table on date and client attributes. Finally, it updates web payment and payer counts for the last 7 days in the reporting table to reflect any delayed web payment attributions, ensuring accuracy for recent dates. The InsertDate column is populated with the current timestamp upon insertion.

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
    PROC["sp_insert_RPT_client_Amex_digital"]
    SRC1[("CLIENT_ANALYTICS.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimCustomerEmail")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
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
| CLIENT_ANALYTICS.dbo.Web_Waterfall_Metrics_Data_Client |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerEmail |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.RadiusCall |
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
