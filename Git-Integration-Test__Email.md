# Email

---

## Description

_Add report description here._

---

## Pages

### Dashboard
![Dashboard](Git%20Integration%20Test_Email_page1.png)



### Month-Letter
![Month-Letter](Git%20Integration%20Test_Email_page2.png)



### Month-Domain
![Month-Domain](Git%20Integration%20Test_Email_page3.png)



### Month-Send Domain
![Month-Send Domain](Git%20Integration%20Test_Email_page4.png)



### Client-Letter
![Client-Letter](Git%20Integration%20Test_Email_page5.png)



### Month
![Month](Git%20Integration%20Test_Email_page6.png)



### Click Detail
![Click Detail](Git%20Integration%20Test_Email_page7.png)



### Lifetime Email
![Lifetime Email](Git%20Integration%20Test_Email_page8.png)



### Tail Report
![Tail Report](Git%20Integration%20Test_Email_page9.png)



### Daily Detail
![Daily Detail](Git%20Integration%20Test_Email_page10.png)



### Hourly Detail
![Hourly Detail](Git%20Integration%20Test_Email_page11.png)



### Spam Report
![Spam Report](Git%20Integration%20Test_Email_page12.png)



### Sandbox
![Sandbox](Git%20Integration%20Test_Email_page13.png)



### Definitions
![Definitions](Git%20Integration%20Test_Email_page14.png)



---

## Sources

| TableName             | Source Type | Database         | Schema | Table                 |
| --------------------- | ----------- | ---------------- | ------ | --------------------- |
| RPT_Email             | SQL         | CLIENT_ANALYTICS | dbo    | RPT_email_daily       |
| RPT_email_firstmo_unq | SQL         | CLIENT_ANALYTICS | dbo    | RPT_email_firstmo_unq |

---

## DAX Tables

| TableName                                              | Expression                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DateTableTemplate_e605ec90-3770-48c2-9e4d-510e2a16d20a | Calendar(Date(2015,1,1), Date(2015,1,1))                                                                                                                                                                                                                                                                                                                            |
| LocalDateTable_3c0d0f3a-9e3f-4d3e-aba1-114670b63407    | Calendar(Date(Year(MIN('Rpt_Email_Spampage'[Spam Date])), 1, 1), Date(Year(MAX('Rpt_Email_Spampage'[Spam Date])), 12, 31))                                                                                                                                                                                                                                          |
| LocalDateTable_3fa1cbff-5283-4e64-a63c-7c7bcd3dc53a    | Calendar(Date(Year(MIN('RPT_email_hourly'[InsertDate])), 1, 1), Date(Year(MAX('RPT_email_hourly'[InsertDate])), 12, 31))                                                                                                                                                                                                                                            |
| LocalDateTable_59c1b1c6-207a-4fd4-8a94-7b5daa243940    | Calendar(Date(Year(MIN('RPT_Email'[Month Date])), 1, 1), Date(Year(MAX('RPT_Email'[Month Date])), 12, 31))                                                                                                                                                                                                                                                          |
| LocalDateTable_659c70f7-8713-4a23-ab27-5a2822e81db4    | Calendar(Date(Year(MIN('EmailRPT_Clicks'[send_date])), 1, 1), Date(Year(MAX('EmailRPT_Clicks'[send_date])), 12, 31))                                                                                                                                                                                                                                                |
| LocalDateTable_797f3d65-8300-440b-a52b-3077b4989d0c    | Calendar(Date(Year(MIN('Rpt_Email_Spampage'[Report Date])), 1, 1), Date(Year(MAX('Rpt_Email_Spampage'[Report Date])), 12, 31))                                                                                                                                                                                                                                      |
| LocalDateTable_8fe08b82-c163-4cac-889f-30ce08e9f541    | Calendar(Date(Year(MIN('RPT_email_response_curve'[Month Date])), 1, 1), Date(Year(MAX('RPT_email_response_curve'[Month Date])), 12, 31))                                                                                                                                                                                                                            |
| LocalDateTable_9b898957-68dc-4844-8976-5e474f2b71a5    | Calendar(Date(Year(MIN('RPT_email_firstmo_unq'[first_send_event_month])), 1, 1), Date(Year(MAX('RPT_email_firstmo_unq'[first_send_event_month])), 12, 31))                                                                                                                                                                                                          |
| LocalDateTable_adf65077-e6e5-4ced-834c-80b39300c045    | Calendar(Date(Year(MIN('EmailRPT_Clicks'[Month Date])), 1, 1), Date(Year(MAX('EmailRPT_Clicks'[Month Date])), 12, 31))                                                                                                                                                                                                                                              |
| LocalDateTable_b54473ba-b5cd-482d-ba30-05cd6623aa62    | Calendar(Date(Year(MIN('vw_DimEmailCostSave'[CalendarDate])), 1, 1), Date(Year(MAX('vw_DimEmailCostSave'[CalendarDate])), 12, 31))                                                                                                                                                                                                                                  |
| LocalDateTable_b7d67602-3e79-4fd2-bf22-ba79b4e39ede    | Calendar(Date(Year(MIN('RPT_Email'[send_date])), 1, 1), Date(Year(MAX('RPT_Email'[send_date])), 12, 31))                                                                                                                                                                                                                                                            |
| LocalDateTable_cc70e8d5-705d-496b-ba99-8e13229e837d    | Calendar(Date(Year(MIN('RPT_email_response_curve'[send_date])), 1, 1), Date(Year(MAX('RPT_email_response_curve'[send_date])), 12, 31))                                                                                                                                                                                                                              |
| LocalDateTable_da5de468-2f90-4351-a3c5-011d2903aebe    | Calendar(Date(Year(MIN('Rpt_Email_Spampage'[Delivered Date])), 1, 1), Date(Year(MAX('Rpt_Email_Spampage'[Delivered Date])), 12, 31))                                                                                                                                                                                                                                |
| LocalDateTable_e256bf4b-0e55-45a0-9d58-06314758b4de    | Calendar(Date(Year(MIN('RPT_email_hourly'[event_date])), 1, 1), Date(Year(MAX('RPT_email_hourly'[event_date])), 12, 31))                                                                                                                                                                                                                                            |
| Views                                                  | { ("Letter", NAMEOF('Rpt_Email_Spampage'[Letter]), 0), ("CRM", NAMEOF('Rpt_Email_Spampage'[CRM]), 1), ("Send Domain", NAMEOF('Rpt_Email_Spampage'[Send Domain]), 2), ("Client Stream", NAMEOF('Rpt_Email_Spampage'[ClientStream]), 3), ("Report Week", NAMEOF('Rpt_Email_Spampage'[Report Week]), 4), ("Spam Month", NAMEOF('Rpt_Email_Spampage'[Spam Month]), 5) } |

---

## Data Model

```mermaid
erDiagram
    RPT_Email["RPT_Email"] {
        string clientid FK
    }
    RPT_email_firstmo_unq["RPT_email_firstmo_unq"] {
        string clientid FK
    }
    EmailRPT_Clicks["EmailRPT_Clicks"] {
        string clientid FK
    }
    vw_Amex_ClientCodes_LookupTable["vw_Amex_ClientCodes_LookupTable"] {
        string ClientCode PK
    }
    RPT_email_hourly["RPT_email_hourly"] {
        string clientsclientid FK
    }
    RPT_email_response_curve["RPT_email_response_curve"] {
        string clientid FK
    }
    Rpt_Email_Spampage["Rpt_Email_Spampage"] {
        string ClientId FK
    }
    EmailRPT_Clicks }o--|| vw_Amex_ClientCodes_LookupTable : "clientid → ClientCode"
    RPT_Email }o--|| vw_Amex_ClientCodes_LookupTable : "clientid → ClientCode"
    RPT_email_firstmo_unq }o--|| vw_Amex_ClientCodes_LookupTable : "clientid → ClientCode"
    RPT_email_hourly }o--|| vw_Amex_ClientCodes_LookupTable : "clientsclientid → ClientCode"
    RPT_email_response_curve }o--|| vw_Amex_ClientCodes_LookupTable : "clientid → ClientCode"
    Rpt_Email_Spampage }o--|| vw_Amex_ClientCodes_LookupTable : "ClientId → ClientCode"
```

_Solid line = active relationship, dashed = inactive. → single-direction filter, ⇄ bidirectional filter. Only key columns used in relationships are shown; see Schema for all columns._

### Relationships

| From Table               | From Column     | To Table                        | To Column  | Cardinality | Cross Filter | Active |
| ------------------------ | --------------- | ------------------------------- | ---------- | ----------- | ------------ | ------ |
| EmailRPT_Clicks          | clientid        | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1         | Single       | Yes    |
| RPT_Email                | clientid        | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1         | Single       | Yes    |
| RPT_email_firstmo_unq    | clientid        | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1         | Single       | Yes    |
| RPT_email_hourly         | clientsclientid | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1         | Single       | Yes    |
| RPT_email_response_curve | clientid        | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1         | Single       | Yes    |
| Rpt_Email_Spampage       | ClientId        | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1         | Single       | Yes    |

<details>
<summary>Auto date/time relationships (13) — generated by Power BI's Auto date/time setting</summary>

| Table                    | Date Column            |
| ------------------------ | ---------------------- |
| RPT_Email                | send_date              |
| EmailRPT_Clicks          | send_date              |
| RPT_email_firstmo_unq    | first_send_event_month |
| RPT_Email                | Month Date             |
| RPT_email_hourly         | event_date             |
| RPT_email_hourly         | InsertDate             |
| RPT_email_response_curve | send_date              |
| RPT_email_response_curve | Month Date             |
| EmailRPT_Clicks          | Month Date             |
| Rpt_Email_Spampage       | Report Date            |
| Rpt_Email_Spampage       | Spam Date              |
| Rpt_Email_Spampage       | Delivered Date         |
| vw_DimEmailCostSave      | CalendarDate           |

</details>

---

## Schema

| TableName             | Column                         | DataType |
| --------------------- | ------------------------------ | -------- |
| RPT_Email             | client                         | string   |
| RPT_Email             | LTR                            | string   |
| RPT_Email             | requested                      | int64    |
| RPT_Email             | whitelist_scrubbed             | int64    |
| RPT_Email             | optout_scrubbed                | int64    |
| RPT_Email             | invalid_email_scrubbed         | int64    |
| RPT_Email             | sent                           | int64    |
| RPT_Email             | bounced                        | int64    |
| RPT_Email             | delivered                      | int64    |
| RPT_Email             | unq_opens                      | int64    |
| RPT_Email             | optouts                        | int64    |
| RPT_Email             | marked_as_spam                 | int64    |
| RPT_Email             | clicks                         | int64    |
| RPT_Email             | payers                         | int64    |
| RPT_Email             | payments                       | double   |
| RPT_Email             | Month-Year                     |          |
| RPT_Email             | send_date                      | dateTime |
| RPT_Email             | YYYYMM                         |          |
| RPT_Email             | crm                            | string   |
| RPT_Email             | email_domain                   | string   |
| RPT_Email             | Month Date                     |          |
| RPT_Email             | clientid                       | string   |
| RPT_Email             | ClientParent                   | string   |
| RPT_Email             | ClientStreamId                 | string   |
| RPT_Email             | ClientStream                   | string   |
| RPT_Email             | total_opens                    | int64    |
| RPT_Email             | SendDomain                     | string   |
| RPT_Email             | OfficeID                       | string   |
| RPT_Email             | CustomerState                  | string   |
| RPT_Email             | Regulatory/Descretionary       | string   |
| RPT_Email             | Cost Save Flag                 | string   |
| RPT_Email             | Letter Cost                    | double   |
| RPT_Email             | Email Cost                     | double   |
| RPT_Email             | Cost Save                      | double   |
| RPT_Email             | Cost Save $                    |          |
| RPT_email_firstmo_unq | first_send_event_month         | dateTime |
| RPT_email_firstmo_unq | client                         | string   |
| RPT_email_firstmo_unq | crm                            | string   |
| RPT_email_firstmo_unq | unq_account_requested          | int64    |
| RPT_email_firstmo_unq | unq_account_whitelist_scrubbed | int64    |
| RPT_email_firstmo_unq | unq_account_optout_scrubbed    | int64    |
| RPT_email_firstmo_unq | unq_account_email_scrubbed     | int64    |
| RPT_email_firstmo_unq | unq_account_sent               | int64    |
| RPT_email_firstmo_unq | unq_account_bounced            | int64    |
| RPT_email_firstmo_unq | unq_account_delivered          | int64    |
| RPT_email_firstmo_unq | unq_account_opens              | int64    |
| RPT_email_firstmo_unq | unq_account_optouts            | int64    |
| RPT_email_firstmo_unq | unq_account_marked_as_spam     | int64    |
| RPT_email_firstmo_unq | unq_account_clicks             | int64    |
| RPT_email_firstmo_unq | payers                         | int64    |
| RPT_email_firstmo_unq | payments                       | double   |
| RPT_email_firstmo_unq | Month-Year                     |          |
| RPT_email_firstmo_unq | YYYYMM                         |          |
| RPT_email_firstmo_unq | first_send_acccounts           | int64    |
| RPT_email_firstmo_unq | clientid                       | string   |
| RPT_email_firstmo_unq | ClientParent                   | string   |
| RPT_email_firstmo_unq | ClientStreamId                 | string   |
| RPT_email_firstmo_unq | ClientStream                   | string   |

---

## Measures

| TableName             | Measure                     | Expression                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RPT_Email             | Bounce Rate                 | DIVIDE(CALCULATE(SUM(RPT_Email[bounced])),CALCULATE(SUM(RPT_Email[sent])))                                                                                                                                                                                                                                                                                                                                                                              |
| RPT_Email             | Delivered Rate              | DIVIDE(CALCULATE(SUM(RPT_Email[delivered])),CALCULATE(SUM(RPT_Email[sent])))                                                                                                                                                                                                                                                                                                                                                                            |
| RPT_Email             | Open Rate                   | DIVIDE(CALCULATE(SUM(RPT_Email[unq_opens])),CALCULATE(SUM(RPT_Email[delivered])))                                                                                                                                                                                                                                                                                                                                                                       |
| RPT_Email             | Optout Rate                 | DIVIDE(CALCULATE(SUM(RPT_Email[optouts])),CALCULATE(SUM(RPT_Email[delivered])))                                                                                                                                                                                                                                                                                                                                                                         |
| RPT_Email             | Spam Rate                   | DIVIDE(CALCULATE(SUM(RPT_Email[marked_as_spam])),CALCULATE(SUM(RPT_Email[delivered])))                                                                                                                                                                                                                                                                                                                                                                  |
| RPT_Email             | Click Rate                  | DIVIDE(CALCULATE(SUM(RPT_Email[clicks])),CALCULATE(SUM(RPT_Email[delivered])))                                                                                                                                                                                                                                                                                                                                                                          |
| RPT_Email             | Pay Rate                    | DIVIDE(CALCULATE(SUM(RPT_Email[payers])),CALCULATE(SUM(RPT_Email[delivered])))                                                                                                                                                                                                                                                                                                                                                                          |
| RPT_Email             | $ per Delivered             | DIVIDE(CALCULATE(SUM(RPT_Email[payments])),CALCULATE(SUM(RPT_Email[delivered])))                                                                                                                                                                                                                                                                                                                                                                        |
| RPT_Email             | Scrub Rate                  | VAR invalidemailscrubbed = Calculate(sum(RPT_Email[invalid_email_scrubbed])) VAR optoutscrubbed = CALCULATE(SUM(RPT_Email[optout_scrubbed])) VAR whitelistscrubbed = CALCULATE(SUM(RPT_Email[whitelist_scrubbed])) VAR requested = CALCULATE(SUM(RPT_Email[requested])) RETURN CALCULATE((invalidemailscrubbed + optoutscrubbed + whitelistscrubbed)/requested)                                                                                         |
| RPT_Email             | TopN+Others                 | VAR ClientbySent = RANKX(ALL(RPT_Email[client]),calculate(SUM(RPT_Email[sent])),,DESC,Dense) RETURN IF(ClientbySent <= 'Select Top N Clients'[Select Top N Clients Value] , calculate(SUM(RPT_Email[sent])), BLANK())                                                                                                                                                                                                                                   |
| RPT_Email             | Top10+Other by Letter       | VAR LettersbySent = RANKX(ALL(RPT_Email[LTR]),calculate(SUM(RPT_Email[sent])),,DESC,Dense) RETURN IF(LettersbySent <= 'Select Top N Clients'[Select Top N Clients Value] , calculate(SUM(RPT_Email[sent])), BLANK())                                                                                                                                                                                                                                    |
| RPT_Email             | Top10+Other by Domain       | VAR DomainsbySent = RANKX(ALL(RPT_Email[email_domain]),calculate(SUM(RPT_Email[sent])),,DESC,Dense) RETURN IF(DomainsbySent <= 'Select Top N Clients'[Select Top N Clients Value] , calculate(SUM(RPT_Email[sent])), BLANK())                                                                                                                                                                                                                           |
| RPT_Email             | Email DateRange             | ```  VAR RangeStart = Min(RPT_Email[send_date]) VAR RangeEnd = Max(RPT_Email[send_date]) Return CONCATENATE(CONCATENATE(format(RangeStart,"MMM-YY")," - "),format(RangeEnd,"MMM-YY")) ```                                                                                                                                                                                                                                                               |
| RPT_Email             | Overall Open Rate           | DIVIDE(CALCULATE(SUM(RPT_Email[total_opens])),CALCULATE(SUM(RPT_Email[delivered])))                                                                                                                                                                                                                                                                                                                                                                     |
| RPT_Email             | Bottom10+Other by Letter    | VAR LettersbySent = RANKX(ALL(RPT_Email[LTR]),calculate(SUM(RPT_Email[sent])),,ASC,Dense) RETURN IF(LettersbySent <= 'Select Top N Clients'[Select Top N Clients Value] , calculate(SUM(RPT_Email[sent])), BLANK())                                                                                                                                                                                                                                     |
| RPT_Email             | Email title DateRange       | ```  VAR RangeStart = Min(RPT_Email[send_date]) VAR RangeEnd = Max(RPT_Email[send_date]) Return ----CONCATENATE(CONCATENATE(RangeStart," - "),RangeEnd) CONCATENATE("Monthly Email Performance " ,  CONCATENATE(CONCATENATE(format(RangeStart,"MMM-YY")," - "),format(RangeEnd,"MMM-YY"))) ```                                                                                                                                                          |
| RPT_Email             | Email Daily title DateRange | ```  VAR RangeStart = Min(RPT_Email[send_date]) VAR RangeEnd = Max(RPT_Email[send_date]) Return ----CONCATENATE(CONCATENATE(RangeStart," - "),RangeEnd) CONCATENATE("Daily Email Performance " , CONCATENATE(CONCATENATE(RangeStart," - "),RangeEnd)) ```                                                                                                                                                                                               |
| RPT_Email             | Top10+Other by SendDomain   | VAR SendDomainsbySent = RANKX(ALL(RPT_Email[SendDomain]),calculate(SUM(RPT_Email[sent])),,DESC,Dense) RETURN IF(SendDomainsbySent <= 'Select Top N Clients'[Select Top N Clients Value] , calculate(SUM(RPT_Email[sent])), BLANK())                                                                                                                                                                                                                     |
| RPT_Email             | Clicks to Opens             | DIVIDE(CALCULATE(SUM(RPT_Email[clicks])),CALCULATE(SUM(RPT_Email[unq_opens])))                                                                                                                                                                                                                                                                                                                                                                          |
| RPT_email_firstmo_unq | Unq Scrub Rate              | VAR invalidemailscrubbed = Calculate(sum(RPT_email_firstmo_unq[unq_account_email_scrubbed])) VAR optoutscrubbed = CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_optout_scrubbed])) VAR whitelistscrubbed = CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_whitelist_scrubbed])) VAR requested = CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_requested])) RETURN CALCULATE((invalidemailscrubbed + optoutscrubbed + whitelistscrubbed)/requested) |
| RPT_email_firstmo_unq | Unq Bounce Rate             | DIVIDE(CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_bounced])),CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_sent])))                                                                                                                                                                                                                                                                                                                              |
| RPT_email_firstmo_unq | Unq Delivered Rate          | DIVIDE(CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_delivered])),CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_sent])))                                                                                                                                                                                                                                                                                                                            |
| RPT_email_firstmo_unq | Unq Open Rate               | DIVIDE(CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_opens])),CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_delivered])))                                                                                                                                                                                                                                                                                                                           |
| RPT_email_firstmo_unq | Unq Optout Rate             | DIVIDE(CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_optouts])),CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_delivered])))                                                                                                                                                                                                                                                                                                                         |
| RPT_email_firstmo_unq | Unq Spam Rate               | DIVIDE(CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_marked_as_spam])),CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_delivered])))                                                                                                                                                                                                                                                                                                                  |
| RPT_email_firstmo_unq | Unq Click Rate              | DIVIDE(CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_clicks])),CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_delivered])))                                                                                                                                                                                                                                                                                                                          |
| RPT_email_firstmo_unq | Unq Pay Rate                | DIVIDE(CALCULATE(SUM(RPT_email_firstmo_unq[payers])),CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_delivered])))                                                                                                                                                                                                                                                                                                                                      |
| RPT_email_firstmo_unq | Unq $ per Delivered         | DIVIDE(CALCULATE(SUM(RPT_email_firstmo_unq[payments])),CALCULATE(SUM(RPT_email_firstmo_unq[unq_account_delivered])))                                                                                                                                                                                                                                                                                                                                    |
| RPT_email_firstmo_unq | Lifetime Email DateRange    | ```  VAR RangeStart = Min(RPT_email_firstmo_unq[first_send_event_month]) VAR RangeEnd = Max(RPT_email_firstmo_unq[first_send_event_month]) Return -----CONCATENATE(CONCATENATE(RangeStart," - "),RangeEnd) CONCATENATE("Lifetime Email Performance " , CONCATENATE(CONCATENATE(format(RangeStart,"MMM-YY")," - "),format(RangeEnd,"MMM-YY")))  ```                                                                                                      |

---

## Users

| # | UserId |
|---|--------|
| 1 | Amod.Ramugade@radiusgs.com |
| 2 | Meraj.Sayyed@radiusgs.com |
| 3 | donald.schnabel@radiusgs.com |
| 4 | Sankeerth.Mamidi@radiusgs.com |
| 5 | Jessica.Rushing@radiusgs.com |
| 6 | Serena.Griffiths@radiusgs.com |
| 7 | Shouvik.Maitra@radiusgs.com |
| 8 | Rahil.Ansari@radiusgs.com |
| 9 | yer.vang@radiusgs.com |
| 10 | Heather.Hageman@radiusgs.com |
| 11 | Paul.Macolino@radiusgs.com |
| 12 | bilal.shaikh@radiusgs.com |
| 13 | Scott.Bogar@radiusgs.com |
| 14 | bob.ruff@radiusgs.com |
| 15 | linda.geisler@radiusgs.com |
| 16 | chad.schaefer@radiusgs.com |
| 17 | Stanley.Martin@radiusgs.com |
| 18 | doug.whitcomb@radiusgs.com |
| 19 | Joshua.Gossman@radiusgs.com |
| 20 | Marshall.Rodrigues@radiusgs.com |
| 21 | Nadim.Shaikh@radiusgs.com |
| 22 | pete.afflerbach@radiusgs.com |
| 23 | Andrea.Marks@radiusgs.com |
| 24 | Shannon.Watson@radiusgs.com |
| 25 | jeremiah.reichert@radiusgs.com |
| 26 | Jessica.Staggs@radiusgs.com |
| 27 | steve.leckerman@radiusgs.com |

---

## Point of Contact

analytics@radiusgs.com
