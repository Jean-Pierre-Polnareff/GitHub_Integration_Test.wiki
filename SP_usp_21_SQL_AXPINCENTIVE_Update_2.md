# usp_21_SQL_AXPINCENTIVE_Update_2

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_21_SQL_AXPINCENTIVE_Update_2 |

---

## Description

The stored procedure usp_21_SQL_AXPINCENTIVE_Update processes call data to generate an AXP Incentive report. It begins by determining the target month for processing, either from a provided execution date or by default using the current date minus three days. It then extracts relevant event hits from the CM_EVNTSAPI table for specific AXP incentive categories (FRP, Optima, Settlement, Reinstatement) within the calculated end month. 

Next, it retrieves call details from CM_CALLEXPORT for the same month, filtering for a specific vendor (Veldos) and excluding certain agent IDs. It processes account numbers to create standardized identifiers and flags for accounts containing hyphens. The procedure then fetches CRM data from a linked server for two scenarios: accounts with hyphenated identifiers (using processed ID2) and accounts with numeric identifiers (using raw account numbers), combining results into a unified CRM dataset.

This CRM data is further split into four specialized tables based on incentive type indicators (FRP status, OA qualification, reinstatement status, settlement dates). For each incentive type, the procedure identifies successful and solicitation calls, processes them to find unique instances and missed solicitations, and calculates key metrics like solicitation time, success time, and call counts. It then joins call details with the corresponding CRM data to enrich each record with file numbers, dates, statuses, and specific field values.

All processed records from the four incentive types are combined into a single result set. This is joined with the original call details to produce the final dataset, which is then inserted into the CM_AXPINCREP table after clearing existing entries for the target month. The procedure concludes by exporting the results to a CSV file via BCP and sending an email notification with the report attached, using a predefined subject and body that include processing dates and record counts. Email distribution lists and sender addresses are hardcoded, with CC addresses provided as a parameter. The procedure utilizes temporary tables extensively for intermediate processing and ensures data uniqueness through row numbering and filtering steps.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @mail_to | VARCHAR(1500) | INPUT |
| @mail_cc | VARCHAR(1500) | INPUT |
| @exec_date | DATETIME | INPUT |

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @prefix_subject | AS |
| @Call_Date | DATETIME |
| @End_Month | DATETIME |
| @tab | CHAR(1) |
| @query1 | VARCHAR |
| @folder | VARCHAR(255) |
| @cmd | VARCHAR(300) |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_21_SQL_AXPINCENTIVE_Update_2"]
    SRC1[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_AccountMiscData")] --> PROC
    SRC2[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_Action")] --> PROC
    SRC3[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_RpcIndicators")] --> PROC
    SRC4[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.master")] --> PROC
    SRC5[("Speech_Analytics.dbo.cm_connattr")] --> PROC
    SRC6[("dbo.CM_CALLEXPORT")] --> PROC
    SRC7[("dbo.CM_EVNTSAPI")] --> PROC
    PROC --> TGT1[("dbo.CM_AXPINCREP")]
    PROC --> EXT1[["master..xp_cmdshell"]]
    PROC --> EXT2[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_AccountMiscData |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_Action |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_RpcIndicators |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.master |
| Speech_Analytics.dbo.cm_connattr |
| dbo.CM_CALLEXPORT |
| dbo.CM_EVNTSAPI |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| dbo.CM_AXPINCREP | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| master..xp_cmdshell |
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
