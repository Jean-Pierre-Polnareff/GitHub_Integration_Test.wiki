# RPT_Todds_RPT_PlacementHistory

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | RPT_Todds_RPT_PlacementHistory |

---

## Description

This stored procedure is designed to refresh a reporting table with the latest placement history data and then establish specific security permissions for a set of users. When executed, the procedure first removes all existing rows from the target table in the CLIENT_ANALYTICS schema by issuing a TRUNCATE statement, ensuring the table is empty before new data is loaded. Immediately afterward, it populates the same table by selecting every column from a view located in the DW_MSTR_DM schema, effectively copying the current snapshot of placement history into the reporting table. The TRUNCATE‑INSERT pattern guarantees that the table contains only the most recent data extracted from the source view each time the procedure runs.  

Following the data refresh, the procedure executes a series of GRANT statements, each separated by GO batch terminators, to assign privileges on the procedure itself to several domain accounts. For each user, the grants include VIEW DEFINITION, which allows the user to see the procedure’s metadata; EXECUTE, which permits the user to run the procedure; and ALTER, which gives the user the ability to modify the procedure’s definition. These permissions are granted repeatedly for different users, ensuring that each listed individual or group can view, run, and change the procedure as needed. The overall effect is a routine that keeps the placement history report up‑to‑date while controlling who can interact with the underlying code.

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
    PROC["RPT_Todds_RPT_PlacementHistory"]
    SRC1[("DW_MSTR_DM.dbo.vw_Todds_RPT_PlacementHistory")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.Todds_RPT_PlacementHistory")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.vw_Todds_RPT_PlacementHistory |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.Todds_RPT_PlacementHistory | INSERT, TRUNCATE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
