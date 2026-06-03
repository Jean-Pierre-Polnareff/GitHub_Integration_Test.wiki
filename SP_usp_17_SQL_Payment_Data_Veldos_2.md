# usp_17_SQL_Payment_Data_Veldos_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_17_SQL_Payment_Data_Veldos_2 |

---

## Description

This stored procedure orchestrates a daily refresh of payment information for a specific subset of records. It first determines a date window by identifying the most recent date that already has a payment value and the latest date available for the target group, then shifts the end date back by two days to ensure completeness. Using that window, it pulls payment transaction data from an external source, filters out certain transaction types, and aggregates any multiple payments that may have occurred on the same account and date. The aggregated amounts are then used to update the payment received field in the main call export table for matching accounts and dates, applying the updates only to records belonging to the designated group. After the update, any remaining null payment values within the processed date range are set to zero to maintain consistency for downstream processes. The procedure counts how many records received an updated payment amount, builds a descriptive email subject and body that include the current date and the count, and sends the notification to predefined recipients when at least one record was updated. Throughout the execution, temporary tables are used to stage intermediate results and are cleaned up automatically. The routine is designed to be run on a regular schedule to keep the payment received data current and to provide stakeholders with a summary of the activity.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @mail_to | VARCHAR(1500) | INPUT |
| @mail_cc | VARCHAR | INPUT |

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @prefix_subject | AS |
| @Start_Date | DATE |
| @Stop_Date | DATE |
| @totcnt | VARCHAR |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_17_SQL_Payment_Data_Veldos_2"]
    SRC1[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.master")] --> PROC
    SRC2[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.payhistory")] --> PROC
    SRC3[("Speech_Analytics.dbo.cm_connattr")] --> PROC
    PROC --> TGT1[("dbo.CM_CALLEXPORT")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.master |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.payhistory |
| Speech_Analytics.dbo.cm_connattr |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| dbo.CM_CALLEXPORT | UPDATE |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
