# usp_RPT_Envision_Placement

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_Envision_Placement |

---

## Description

This stored procedure refreshes a reporting table that summarizes placement activity for a set of clients. It begins by removing all existing rows from the target table to ensure a clean slate. Then it gathers data from several dimension tables, linking customer records to their associated phone information, client details, and date dimensions. The query filters to include only those customers whose parent client identifier starts with a specific prefix, focusing on a particular subset of the data.  

For each combination of month‑year (derived from the list date) and client classification—determined by the first character of the client identifier—the procedure calculates a series of distinct counts. It tallies unique accounts, the number of accounts that have a valid ten‑digit phone number, those with a sufficiently long address field, and those with a social security number of at least four characters. Additionally, it buckets accounts based on the elapsed months between the customer’s open date and the list date, providing counts for intervals such as less than three months, three to six months, six to nine months, nine to twelve months, twelve to fifteen months, fifteen to eighteen months, and eighteen months or more.  

The results are inserted into the reporting table, producing a snapshot that can be used for trend analysis and performance monitoring over time. The procedure is designed to be run periodically to keep the report up to date with the latest data.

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
    PROC["usp_RPT_Envision_Placement"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.RadiusPhone |

---

## Write Tables

_No write tables._

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
