# usp_Insert_RPT_Web_Waterfall_AXP_Payment_Program_Detail

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_Insert_RPT_Web_Waterfall_AXP_Payment_Program_Detail |

---

## Description

The stored procedure processes web waterfall metrics data to populate a reporting table for AXP payment program details. It begins by creating a temporary table (#t) containing enrollment-related metrics, setting Campaign to 'Enrolled' and Campaign_Order to 2. It then updates description values for specific programs (Apollo to Reinstatement, Oasis to NCO) for dates on or after December 4, 2023, reflecting program decommissioning. 

Next, it creates another temporary table (#t2) for viewed program offers, setting Campaign to 'Viewed' and Campaign_Order to 1. This table includes flags for individual programs (Apollo, FRP, ReAge, Oasis, Care, NCO, Reinstatement) based on description characters. Similar date-based description updates are applied to #t2 for the same program decommissioning logic.

The procedure then combines data into a final table (#final) by: 
1) Taking enrollment records from #t and adding Program_Type from enrollment descriptions 
2) Unpivoting program flags from #t2 into individual rows where flags are active (value > 0), preserving Viewed campaign details

Finally, it truncates the target table [Client_Analytics].[dbo].[RPT_Web_Waterfall_AXP_Payment_Program_Detail] and inserts the combined data. The insert includes a left join to customer dimension data to fetch InitialBalance, conditional on matching Customer/SourceSystem keys and the Enrolled campaign flag. This populates the report with both enrollment and viewed waterfall metrics, adjusted for historical program changes, enriched with customer balance details for enrolled records. The procedure uses NOLOCK hints for read operations to minimize locking impacts.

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
    PROC["usp_Insert_RPT_Web_Waterfall_AXP_Payment_Program_Detail"]
    SRC1[("---CLIENT_ANALYTICS.dbo.RPT_payment_detail")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client")] --> PROC
    PROC --> TGT1[("Client_Analytics.dbo.RPT_Web_Waterfall_AXP_Payment_Program_Detail")]
```

---

## Read Tables

| Table |
|-------|
| ---CLIENT_ANALYTICS.dbo.RPT_payment_detail |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.Web_Waterfall_Metrics_Data_Client |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| Client_Analytics.dbo.RPT_Web_Waterfall_AXP_Payment_Program_Detail | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
