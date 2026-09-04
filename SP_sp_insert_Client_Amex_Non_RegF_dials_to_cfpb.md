# sp_insert_Client_Amex_Non_RegF_dials_to_cfpb

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_Client_Amex_Non_RegF_dials_to_cfpb |

---

## Description

This stored procedure identifies and inserts records of outbound Amex calls made to customers from non-Reg F call centers over the last 31 days into a target analytics table. It begins by setting NOCOUNT ON to suppress row count messages. A temporary table #calls is populated by joining multiple dimension and fact tables: FactCustomerCall (core call data), RadiusCall (call center details), DimSourceSystem, DimCustomer (filtered for active customers), DimDate, DimEmployee, DimClient, DimCustomerProduct, and a lookup view for Amex client codes. The join conditions link calls to their respective dimensions, while the WHERE clause filters for outbound calls from specific non-Reg F call centers ('Non Reg F' or 'Non Reg F 1st party') associated with the 'Veldos' client, excludes calls with HTI in service name or SMS in result, restricts to the last 31 calendar days (using @StartDateTime if provided, else current date), and excludes certain product types. The SELECT clause extracts call details, computes a contact flag, derives a ConsumerID based on suffix and party flag, and includes client parent group and product type. Finally, the procedure inserts new records from #calls into the target table Client_Amex_Non_RegF_dials_to_cfpb by left joining on KeyCustomerCall and inserting only where no match exists (avoiding duplicates), populating fields including call identifiers, customer/client details, timestamps, durations, and derived flags. The operation ensures the target table contains unique, recent call records meeting the specified criteria for downstream analytics.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @StartDateTime | DATETIME |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_Client_Amex_Non_RegF_dials_to_cfpb"]
    SRC1[("CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimCustomerProduct")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.DimEmployee")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.DimSourceSystem")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.FactCustomerCall")] --> PROC
    SRC9[("DW_MSTR_DM.dbo.RadiusCall")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Client_Amex_Non_RegF_dials_to_cfpb")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.vw_Amex_ClientCodes_LookupTable |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerProduct |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.DimEmployee |
| DW_MSTR_DM.dbo.DimSourceSystem |
| DW_MSTR_DM.dbo.FactCustomerCall |
| DW_MSTR_DM.dbo.RadiusCall |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Client_Amex_Non_RegF_dials_to_cfpb | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
