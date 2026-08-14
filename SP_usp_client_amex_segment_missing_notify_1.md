# usp_client_amex_segment_missing_notify_1

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | usp_client_amex_segment_missing_notify_1 |

---

## Description

The stored procedure begins by turning off row‑count messages to keep the output clean. It then prepares a fixed email body that informs recipients that certain American Express client identifiers lack a defined segment group, which would cause those clients to be omitted from Power BI reports, and asks the analytics team to supply the missing information.  

Next, the procedure removes any existing temporary table used for staging and creates a new one. It populates this table by joining a lookup view of American Express segment descriptions with the customer dimension table. The join matches client codes, and the query filters for customers whose list date falls within the past year, whose source system indicates an American Express origin, whose segment group is currently null, and whose client identifier is not empty. For each qualifying client, it counts the number of placements recorded in the last year and stores the client ID, segment description, segment group (which will be null), and the placement count in the temporary table.  

After the table is filled, the procedure checks whether any rows were inserted. If the count is greater than zero, it triggers the database mail system to send an email. The email uses a predefined profile and sender address, includes the previously prepared message body, sets a subject line indicating missing segment groups, and attaches the contents of the temporary table as a query result file with column headers. This notification alerts the relevant team to provide the missing segment‑group data for the identified American Express clients.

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
    PROC["usp_client_amex_segment_missing_notify_1"]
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
