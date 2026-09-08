# rpt_RPT_Monthly_ActiveInventory

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | rpt_RPT_Monthly_ActiveInventory |

---

## Description

The stored procedure begins by clearing out two destination tables in the CLIENT_ANALYTICS schema, ensuring they contain no existing data before the refresh process. It then populates the historical table by copying all rows from a predefined view that aggregates active inventory history. Following that, it fills the summary table by selecting specific columns—such as client stream identifiers, client IDs, state information, activity flags, placement months, and associated amounts and account counts—from a source table in the DW_MSTR_DM schema. After the data load steps, the procedure proceeds to assign a series of permissions on itself to multiple domain accounts. For each listed user or group, it grants the ability to view the procedure’s definition, to execute it, and to alter its contents. These grant statements are repeated for each principal, thereby providing read, run, and modification rights to the procedure for the specified individuals or teams. The overall effect is a routine that refreshes reporting tables with the latest active inventory data while maintaining controlled access controls for the procedure itself.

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
    PROC["rpt_RPT_Monthly_ActiveInventory"]
    SRC1[("DW_MSTR_DM.dbo.TblRptActiveInventoryHist")] --> PROC
    SRC2[("dbo.vw_FACS_RptActiveInventoryHist")] --> PROC
    PROC --> TGT1[("dbo.RPT_Monthly_ActiveInventoryHist")]
    PROC --> TGT2[("dbo.RPT_Monthly_ActiveInventoryTotal")]
    PROC --> TGT3[("CLIENT_ANALYTICS.dbo.RPT_Monthly_ActiveInventoryTotal")]
    PROC --> TGT4[("CLIENT_ANALYTICS.dbo.RPT_Monthly_ActiveInventoryHist")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.TblRptActiveInventoryHist |
| dbo.vw_FACS_RptActiveInventoryHist |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| dbo.RPT_Monthly_ActiveInventoryHist | INSERT |
| dbo.RPT_Monthly_ActiveInventoryTotal | INSERT |
| CLIENT_ANALYTICS.dbo.RPT_Monthly_ActiveInventoryTotal | TRUNCATE |
| CLIENT_ANALYTICS.dbo.RPT_Monthly_ActiveInventoryHist | TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
