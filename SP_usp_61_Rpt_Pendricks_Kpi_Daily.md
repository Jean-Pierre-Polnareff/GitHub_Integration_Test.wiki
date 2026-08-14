# usp_61_Rpt_Pendricks_Kpi_Daily

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_61_Rpt_Pendricks_Kpi_Daily |

---

## Description

The stored procedure prepares a daily KPI snapshot for the Pendricks business line and loads it into a reporting table. It first derives a date window that corresponds to the most recent complete month, based on the current date minus three days. Using this window, it builds a list of distinct service names and generates a calendar of dates spanning the period.  

Next, the procedure extracts and aggregates several data sets: core call‑center metrics from the Pendricks KPI fact table, outbound SMS totals, letter‑mail counts, email‑send counts, new customer accounts, cancelled accounts, and the total active account base for each service. These intermediate results are stored in temporary tables.  

The procedure then combines the calendar with the service list and left‑joins the aggregated metrics, filling missing values where necessary. It computes a running total of cancelled accounts to derive the cumulative cancellations, calculates the number of accounts available for work each day, and adjusts the available‑accounts column using a lag function to handle the first‑day case.  

Finally, the procedure clears any existing rows for the same date range in the target reporting table, inserts the newly calculated rows, logs the number of rows processed, and sends an email summarizing the execution outcome to a predefined distribution list. The overall effect is to refresh the Pendricks KPI daily report with the latest available data for the prior month.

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
    PROC["usp_61_Rpt_Pendricks_Kpi_Daily"]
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
