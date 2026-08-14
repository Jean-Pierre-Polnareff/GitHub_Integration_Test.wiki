# usp_61_Rpt_Pendricks_Kpi_Daily_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_61_Rpt_Pendricks_Kpi_Daily_1 |

---

## Description

This stored procedure builds a daily KPI report for the Pendrick service line by aggregating data from several source tables and loading the results into a reporting table. It first determines the start and end dates for the most recent complete month, converting those dates into both datetime and integer formats for use in various queries. Temporary tables are created to hold distinct service names, a calendar of dates for the target month, and mappings between internal service identifiers and the Pendrick service names used in the source systems.

The procedure then extracts call‑center metrics from a fact table, summing offered, abandoned, answered, and other call‑related fields, and groups them by service name and date. Parallel streams gather letter, email, SMS, new‑account, cancelled‑account, and total‑account counts, each aggregated to the service‑name‑day level. These streams are joined to the date‑service matrix to produce a comprehensive row for every service and each day in the month.

Missing cumulative cancelled‑account values are forward‑filled using an outer apply that looks up the most recent prior value. A lag function adjusts the available‑accounts column to reflect the prior day’s balance. Finally, the procedure clears any existing rows for the target month in the destination reporting table, inserts the newly calculated rows, logs the row count, and sends an email summary confirming the execution. The overall effect is a refreshed, daily‑granular KPI snapshot for Pendrick services ready for downstream reporting.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @End_Month | DATETIME |
| @Start_Month | DATETIME |
| @End_Month_i | BIGINT |
| @Start_Month_i | BIGINT |
| @tab | CHAR(1) |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_61_Rpt_Pendricks_Kpi_Daily_1"]
    SRC1[("CLIENT_ANALYTICS.dbo.DimPendrickServiceCrm")] --> PROC
    SRC2[("CLIENT_ANALYTICS.dbo.DimServiceNames")] --> PROC
    SRC3[("CLIENT_ANALYTICS.dbo.FactPendrcksKPI")] --> PROC
    SRC4[("DW_MSTR_DM.dbo.DimClient")] --> PROC
    SRC5[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC6[("DW_MSTR_DM.dbo.FactCustomerLetter")] --> PROC
    SRC7[("DW_MSTR_DM.dbo.FactLIveVoxSMSSummary")] --> PROC
    SRC8[("DW_MSTR_DM.dbo.Radius_EmailReportData")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Pendricks_KPI_Daily")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.DimPendrickServiceCrm |
| CLIENT_ANALYTICS.dbo.DimServiceNames |
| CLIENT_ANALYTICS.dbo.FactPendrcksKPI |
| DW_MSTR_DM.dbo.DimClient |
| DW_MSTR_DM.dbo.DimCustomer |
| DW_MSTR_DM.dbo.FactCustomerLetter |
| DW_MSTR_DM.dbo.FactLIveVoxSMSSummary |
| DW_MSTR_DM.dbo.Radius_EmailReportData |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Pendricks_KPI_Daily | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
