# usp_client_amex_segment_missing_notify

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_client_amex_segment_missing_notify |

---

## Description

The stored procedure is designed to identify American Express (Amex) client identifiers that have had placements within the past year but do not yet have an associated segment group defined in the analytics database. It begins by enabling a setting that suppresses row‑count messages to keep output clean. A variable is prepared to hold the body text of an email notification, explaining that missing segment groups will prevent those clients from appearing correctly in Power BI reports and requesting that the relevant data be sent to a specific analytics mailbox.

Next, the procedure creates a temporary staging table by performing a right join between a lookup view of Amex client codes and the dimension customer table. The join filters for customers whose list date falls within the last year, whose source system begins with 'Amex', whose client identifier is not blank, and whose segment group in the lookup view is currently null. The query aggregates the results by client ID, segment description, and segment group, counting how many placements each client has had in the specified period and inserts those rows into the temporary table.

After populating the table, the procedure checks whether any rows were captured. If the count is greater than zero, it invokes the Database Mail system to send an email. The email uses the server’s default profile, originates from a designated data‑warehouse address, is addressed to a list of analytics and operations recipients, and copies additional stakeholders. The subject line indicates that Amex client IDs are missing segment groups, the body contains the predefined message, and the query result—containing the client IDs, their descriptions, and the placement counts—is attached as a file with column headers included. If no missing segment groups are found, the procedure completes without sending any notification. Overall, the routine automates the detection and communication of data gaps that could affect reporting accuracy.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @body1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_client_amex_segment_missing_notify"]
    SRC1[("DW_MSTR_DM.dbo.DimCustomer")] --> PROC
    SRC2[("dw_staging.dbo.TMP_axp_clientid_missing_seggroup")] --> PROC
    SRC3[("dw_staging.dbo.TMP_axp_clientid_missing_seggroup'")] --> PROC
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.DimCustomer |
| dw_staging.dbo.TMP_axp_clientid_missing_seggroup |
| dw_staging.dbo.TMP_axp_clientid_missing_seggroup' |

---

## Write Tables

_No write tables._

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
