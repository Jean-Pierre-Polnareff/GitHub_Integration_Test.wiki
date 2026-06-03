# usp_02_SQL_Compliance_Sampling

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_02_SQL_Compliance_Sampling |

---

## Description

The stored procedure automates a compliance‑sampling workflow for call records. It begins by establishing the date range for processing—using the prior day as the execution point, deriving the end‑of‑month boundary and a 48‑hour look‑back window. Distinct agent identifiers are extracted from the call export table, excluding certain test agents, and a target sampling matrix is created that defines how many calls of each duration and outcome category each agent should receive.

The procedure then gathers all calls for those agents within the defined window, joins them with disposition categories, and flags any calls that have already been sampled. By aggregating the already‑sampled calls per agent, it calculates the remaining quota needed to meet the targets. Agents whose calls were sampled in the last 48 hours are removed from further consideration to avoid over‑sampling.

Next, the remaining eligible calls are classified into categories such as short RPC, medium RPC, long RPC, PTP, TPC, and LM. For each category, the procedure computes the number of additional calls required based on a proportion of the distinct agent pool. Using random ordering per agent, it selects the required number of calls from each category, ensuring that no agent receives more than one sample per selection round.

All selected call identifiers are consolidated, and the sampling flag is set on the corresponding records in the source table. Additionally, all calls belonging to a specific client group are automatically flagged. Finally, the procedure summarizes the total number of newly sampled calls, builds an email body and subject, and dispatches the notification to a predefined list of recipients when any calls were processed. This end‑to‑end process ensures a randomized, quota‑based sample of calls for compliance review while preventing duplicate sampling within a short timeframe.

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
| @Exe_Date | DATETIME |
| @End_Month | DATETIME |
| @Call_Month | DATETIME |
| @Req_RPC250 | INT |
| @Req_RPC400 | INT |
| @Req_RPC600 | INT |
| @Req_PTP | INT |
| @Req_TPC | INT |
| @Req_LM | INT |
| @totcnt | VARCHAR |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_02_SQL_Compliance_Sampling"]
    SRC1[("DBO.#RESULTS_5")] --> PROC
    SRC2[("DBO.#Results_6")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.LU_CLIENT")] --> PROC
    SRC4[("Speech_Analytics.dbo.cm_connattr")] --> PROC
    SRC5[("dbo.#Results")] --> PROC
    SRC6[("dbo.#Results_1")] --> PROC
    SRC7[("dbo.#Results_1_4")] --> PROC
    SRC8[("dbo.#Results_2")] --> PROC
    SRC9[("dbo.#Results_3")] --> PROC
    SRC10[("dbo.#Results_3_1")] --> PROC
    SRC11[("dbo.#Results_3_2")] --> PROC
    SRC12[("dbo.#Results_3_3")] --> PROC
    SRC13[("dbo.#Results_4")] --> PROC
    SRC14[("dbo.#Results_4_1")] --> PROC
    SRC15[("dbo.#Results_4_1_1")] --> PROC
    SRC16[("dbo.#Results_4_2")] --> PROC
    SRC17[("dbo.#Results_4_2_1")] --> PROC
    SRC18[("dbo.#Results_4_2_2")] --> PROC
    SRC19[("dbo.#Results_4_2_3")] --> PROC
    SRC20[("dbo.#Results_4_2_4")] --> PROC
    SRC21[("dbo.#Results_4_2_5")] --> PROC
    SRC22[("dbo.#Results_4_3_1")] --> PROC
    SRC23[("dbo.#Results_4_3_2")] --> PROC
    SRC24[("dbo.#Results_4_3_3")] --> PROC
    SRC25[("dbo.#Results_4_3_4")] --> PROC
    SRC26[("dbo.#Results_4_3_5")] --> PROC
    SRC27[("dbo.#Results_4_3_6")] --> PROC
    SRC28[("dbo.#Results_5")] --> PROC
    SRC29[("dbo.CM_CALLEXPORT")] --> PROC
    SRC30[("dbo.CM_LVCDE")] --> PROC
    PROC --> TGT1[("DBO.CM_CALLEXPORT")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| DBO.#RESULTS_5 |
| DBO.#Results_6 |
| DW_MSTR_DM.dbo.LU_CLIENT |
| Speech_Analytics.dbo.cm_connattr |
| dbo.#Results |
| dbo.#Results_1 |
| dbo.#Results_1_4 |
| dbo.#Results_2 |
| dbo.#Results_3 |
| dbo.#Results_3_1 |
| dbo.#Results_3_2 |
| dbo.#Results_3_3 |
| dbo.#Results_4 |
| dbo.#Results_4_1 |
| dbo.#Results_4_1_1 |
| dbo.#Results_4_2 |
| dbo.#Results_4_2_1 |
| dbo.#Results_4_2_2 |
| dbo.#Results_4_2_3 |
| dbo.#Results_4_2_4 |
| dbo.#Results_4_2_5 |
| dbo.#Results_4_3_1 |
| dbo.#Results_4_3_2 |
| dbo.#Results_4_3_3 |
| dbo.#Results_4_3_4 |
| dbo.#Results_4_3_5 |
| dbo.#Results_4_3_6 |
| dbo.#Results_5 |
| dbo.CM_CALLEXPORT |
| dbo.CM_LVCDE |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| DBO.CM_CALLEXPORT | UPDATE |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
