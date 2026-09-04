# sp_insert_kpi_rpt

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_kpi_rpt |

---

## Description

The stored procedure updates key performance indicator (KPI) reports for call and payment activities by processing new data from operational systems and refreshing reporting tables. It begins by identifying the most recent date already processed in the call KPI table to avoid duplicate processing. New call records from two distinct source systems (FACS and other systems like Amex) are then inserted into a staging table, calculating metrics such as total calls, right-party contacts, promises to pay, and connected calls, grouped by date, client, location, and call direction. For payment data, the procedure first clears the payment KPI table and repopulates it with payment transaction details from the same source systems, excluding specific transaction types (like adjustments, voids, or certain payment categories) and applying special handling for Amex payments (e.g., routing to an India location). Metrics computed include unique payers, total collected amounts, and agency fees, grouped by date, client, and location. Finally, the procedure refreshes two final reporting tables by replacing their contents with data from predefined views that likely format or aggregate the staged KPI data for downstream consumption, ensuring the reports reflect the latest available information. Permission grants are applied to allow specific users or groups to view, execute, and alter the procedure.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @after_c | DATE |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_kpi_rpt"]
    SRC1[("CLIENT_ANALYTICS.dbo.vw_rpt_kpi_calls")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.vw_rpt_kpi_payments")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.DimPaymentTransactionStatus")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.DimPaymentType")] --> PROC
    SRC10[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC11[("DW_MSTR_DM.dbo.FIRST_PAYMENT")] --> PROC
    SRC12[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC13[("DW_MSTR_DM.dbo.FactCustomerPayment")] --> PROC
    SRC14[("DW_MSTR_DM.dbo.LU_CLIENT")] --> PROC
    SRC15[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC16[("DW_MSTR_DM.dbo.LU_DATE")] --> PROC
    SRC17[("DW_MSTR_DM.dbo.LU_EMPLOYEE")] --> PROC
    SRC18[("DW_MSTR_DM.dbo.PAYMENT_FACT")] --> PROC
    SRC19[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    SRC20[("DW_MSTR_DM.dbo.USBankRetail_Codes")] --> PROC
    SRC21[("dw_mstr_dm.dbo.DeskLocation")] --> PROC
    SRC22[("dw_mstr_dm.dbo.TblDeptLocation")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.kpi_rpt_calls")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.kpi_rpt_payments")]
    PROC --> TGT3[("client_analytics.dbo.RPT_KPI_calls")]
    PROC --> TGT4[("client_analytics.dbo.RPT_KPI_payments")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.vw_rpt_kpi_calls |
| CLIENT_ANALYTICS.dbo.vw_rpt_kpi_payments |
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimPaymentTransactionStatus |
| DW_MSTR_DM.dbo.DimPaymentType |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FIRST_PAYMENT |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.FactCustomerPayment |
| DW_MSTR_DM.dbo.LU_CLIENT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.LU_EMPLOYEE |
| DW_MSTR_DM.dbo.PAYMENT_FACT |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.USBankRetail_Codes |
| dw_mstr_dm.dbo.DeskLocation |
| dw_mstr_dm.dbo.TblDeptLocation |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.kpi_rpt_calls | INSERT |
| CLIENT_ANALYTICS.dbo.kpi_rpt_payments | INSERT, TRUNCATE |
| client_analytics.dbo.RPT_KPI_calls | DELETE, INSERT |
| client_analytics.dbo.RPT_KPI_payments | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
