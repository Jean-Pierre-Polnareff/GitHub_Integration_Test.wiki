# usp_RPT_Envision_Placement_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_RPT_Envision_Placement_1 |

---

## Description

The stored procedure begins by clearing the destination reporting table to ensure a fresh load. It then extracts a subset of customer records from the dimensional model, filtering for specific client stream identifiers and linking each customer to their client, date, and optional email information. This extracted data is staged in a temporary work table and indexed on the customer key to improve subsequent join performance.

Next, the procedure enriches the staged customer data by left‑joining telephone information, again storing the result in another temporary table. Using this enriched set, it computes a variety of metrics grouped by month‑year and client stream classification. The classifications map raw stream codes to logical categories such as “Primes,” “Seconds,” “Tert,” and an “Other” bucket.

For each group, the procedure counts distinct customers, as well as distinct customers that possess a valid phone number, address, or social security number. It also segments customers based on the elapsed months between account open date and list date, producing buckets for intervals less than three months, three to six months, six to nine months, nine to twelve months, twelve to fifteen months, fifteen to eighteen months, eighteen to twenty‑one months, twenty‑one to twenty‑four months, and more than twenty‑four months. Additionally, it calculates how many customers have an email address and derives the proportion of customers with email relative to the total customer count.

Finally, the aggregated results are inserted into the reporting table, providing a consolidated view of customer placement characteristics over time for downstream analysis and reporting.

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
    PROC["usp_RPT_Envision_Placement_1"]
    SRC1[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.DimCustomerEmail")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimDate")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.RadiusPhone")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Envision_Placement")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.DimCustomerEmail |
| DW_MSTR_DM.dbo.DimDate |
| DW_MSTR_DM.dbo.RadiusPhone |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Envision_Placement | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
