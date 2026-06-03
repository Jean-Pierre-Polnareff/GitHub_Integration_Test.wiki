# usp_81_SQL_RPT_AXPLEGAL_WLP

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | usp_81_SQL_RPT_AXPLEGAL_WLP |

---

## Description

The stored procedure constructs a comprehensive report on legal accounts by first gathering core account information from a master table and enriching it with related data such as court case statuses, desk assignments, payment histories, consent flags, and RPC indicators. It creates several temporary result sets to apply successive business rules that reclassify accounts between WLP and non‑WLP categories based on factors like linked‑account balances, account age, closure status, and payment activity. Through a series of left joins and conditional expressions, the procedure calculates derived metrics including total paid amounts, payer counts, post‑dated cheque amounts, and various date‑based flags that indicate collector interaction or payment contribution. After the data is cleaned and labeled, the procedure unions two subsets—one for accounts with payments and one for those without—to produce a final consolidated dataset. This dataset is then formatted with user‑friendly column names, additional month labels are generated for placement and payment periods, and the result is inserted into a permanent reporting table. Finally, the procedure emails a CSV attachment of the report to designated recipients, including a summary of the total number of file numbers processed. This end‑to‑end flow extracts, transforms, and loads the required legal‑account analytics into a reporting destination while communicating the outcome via email.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @tab | CHAR(1) |
| @query1 | VARCHAR |
| @body1 | VARCHAR |
| @subject1 | VARCHAR |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["usp_81_SQL_RPT_AXPLEGAL_WLP"]
    SRC1[("CLIENT_ANALYTICS.dbo.CM_WLP_RCODES")] --> PROC
    SRC2[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.AMEX_EMailConsentStatus_Lookup")] --> PROC
    SRC3[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.CourtCaseStatus")] --> PROC
    SRC4[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.CourtCases")] --> PROC
    SRC5[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_EMail_Consent")] --> PROC
    SRC6[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_RpcIndicators")] --> PROC
    SRC7[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.desk")] --> PROC
    SRC8[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.master")] --> PROC
    SRC9[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.payhistory")] --> PROC
    SRC10[("HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.pdc")] --> PROC
    SRC11[("dbo.#Results")] --> PROC
    SRC12[("dbo.#Results_1")] --> PROC
    SRC13[("dbo.#Results_1_1")] --> PROC
    SRC14[("dbo.#Results_2")] --> PROC
    SRC15[("dbo.#Results_2_1")] --> PROC
    SRC16[("dbo.#Results_3")] --> PROC
    SRC17[("dbo.#Results_3_1")] --> PROC
    SRC18[("dbo.#Results_4_1")] --> PROC
    SRC19[("dbo.#Results_5_1")] --> PROC
    SRC20[("dbo.#Results_FNL")] --> PROC
    SRC21[("dbo.#Results_FNL_1")] --> PROC
    SRC22[("dbo.RPT_AXPLEGAL_WLP'")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_AXPLEGAL_WLP")]
    PROC --> EXT1[["msdb.dbo.sp_send_dbmail"]]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.CM_WLP_RCODES |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.AMEX_EMailConsentStatus_Lookup |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.CourtCaseStatus |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.CourtCases |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_EMail_Consent |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.Custom_AMEX_RpcIndicators |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.desk |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.master |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.payhistory |
| HVDB02.CORPGLBDOM.LOCAL.Amex.dbo.pdc |
| dbo.#Results |
| dbo.#Results_1 |
| dbo.#Results_1_1 |
| dbo.#Results_2 |
| dbo.#Results_2_1 |
| dbo.#Results_3 |
| dbo.#Results_3_1 |
| dbo.#Results_4_1 |
| dbo.#Results_5_1 |
| dbo.#Results_FNL |
| dbo.#Results_FNL_1 |
| dbo.RPT_AXPLEGAL_WLP' |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_AXPLEGAL_WLP | DELETE, INSERT |

---

## Called Procedures

| Procedure |
|-----------|
| msdb.dbo.sp_send_dbmail |

---

## Point of Contact

analytics@radiusgs.com
