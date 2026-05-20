# Active Inventory Performance

---

## Description

_Add report description here._

---

## Pages

### Dashboard
![Dashboard](Git%20Integration%20Test_Active%20Inventory%20Performance_page1.png)

_Add page description here._

### Monthly Trend
![Monthly Trend](Git%20Integration%20Test_Active%20Inventory%20Performance_page2.png)

_Add page description here._

### CRM
![CRM](Git%20Integration%20Test_Active%20Inventory%20Performance_page3.png)

_Add page description here._

### Client
![Client](Git%20Integration%20Test_Active%20Inventory%20Performance_page4.png)

_Add page description here._

### List Age
![List Age](Git%20Integration%20Test_Active%20Inventory%20Performance_page5.png)

_Add page description here._

### Customer State
![Customer State](Git%20Integration%20Test_Active%20Inventory%20Performance_page6.png)

_Add page description here._

### Sandbox
![Sandbox](Git%20Integration%20Test_Active%20Inventory%20Performance_page7.png)

_Add page description here._

### Definitions
![Definitions](Git%20Integration%20Test_Active%20Inventory%20Performance_page8.png)

_Add page description here._

---

## Sources

| TableName                  | Source Type | Database         | Schema | Table                      |
| -------------------------- | ----------- | ---------------- | ------ | -------------------------- |
| RPT_Active_Inv_Performance | SQL         | CLIENT_ANALYTICS | dbo    | RPT_Active_Inv_Performance |

---

## DAX Tables

| TableName                                              | Expression                                                                                                                                         |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| DateTableTemplate_e605ec90-3770-48c2-9e4d-510e2a16d20a | Calendar(Date(2015,1,1), Date(2015,1,1))                                                                                                           |
| LocalDateTable_7900d62b-4abe-4caa-9013-7d960776570f    | Calendar(Date(Year(MIN('DimSourceSystem'[InsertDate])), 1, 1), Date(Year(MAX('DimSourceSystem'[InsertDate])), 12, 31))                             |
| LocalDateTable_9e2f3748-266c-47f2-bc01-28de5e126407    | Calendar(Date(Year(MIN('RPT_Active_Inv_Performance (2)'[rpt_month])), 1, 1), Date(Year(MAX('RPT_Active_Inv_Performance (2)'[rpt_month])), 12, 31)) |
| LocalDateTable_d34c2181-819f-4f7d-9961-c8d938171d52    | Calendar(Date(Year(MIN('RPT_Active_Inv_Performance'[rpt_month])), 1, 1), Date(Year(MAX('RPT_Active_Inv_Performance'[rpt_month])), 12, 31))         |

---

## Schema

| TableName                  | Column                | DataType |
| -------------------------- | --------------------- | -------- |
| RPT_Active_Inv_Performance | rpt_month             | dateTime |
| RPT_Active_Inv_Performance | clientparent          | string   |
| RPT_Active_Inv_Performance | ClientId              | string   |
| RPT_Active_Inv_Performance | list_age              | string   |
| RPT_Active_Inv_Performance | balance_group         | string   |
| RPT_Active_Inv_Performance | accounts              | int64    |
| RPT_Active_Inv_Performance | balances              | double   |
| RPT_Active_Inv_Performance | calls                 | int64    |
| RPT_Active_Inv_Performance | unq_calls             | int64    |
| RPT_Active_Inv_Performance | rpc_calls             | int64    |
| RPT_Active_Inv_Performance | unq_rpc_calls         | int64    |
| RPT_Active_Inv_Performance | letters               | int64    |
| RPT_Active_Inv_Performance | unq_letters           | int64    |
| RPT_Active_Inv_Performance | payments              | double   |
| RPT_Active_Inv_Performance | payers                | int64    |
| RPT_Active_Inv_Performance | unq_payers            | int64    |
| RPT_Active_Inv_Performance | Month-Year            |          |
| RPT_Active_Inv_Performance | Active Accounts > 10k | string   |
| RPT_Active_Inv_Performance | ClientStreamId        | string   |
| RPT_Active_Inv_Performance | ClientStream          | string   |
| RPT_Active_Inv_Performance | KeySourceSystem       | int64    |
| RPT_Active_Inv_Performance | YYYYMM                |          |
| RPT_Active_Inv_Performance | CustomerState         | string   |
| RPT_Active_Inv_Performance | MYY                   |          |
| RPT_Active_Inv_Performance | rpt_month_mo          |          |
| RPT_Active_Inv_Performance | rpt_year              |          |
| RPT_Active_Inv_Performance | rpt_month_nbr         |          |
| RPT_Active_Inv_Performance | calls_ib              | int64    |
| RPT_Active_Inv_Performance | unq_calls_ib          | int64    |
| RPT_Active_Inv_Performance | rpc_calls_ib          | int64    |
| RPT_Active_Inv_Performance | unq_rpc_calls_ib      | int64    |
| RPT_Active_Inv_Performance | calls_ob              | int64    |
| RPT_Active_Inv_Performance | unq_calls_ob          | int64    |
| RPT_Active_Inv_Performance | rpc_calls_ob          | int64    |
| RPT_Active_Inv_Performance | unq_rpc_calls_ob      | int64    |
| RPT_Active_Inv_Performance | OfficeID              | string   |
| RPT_Active_Inv_Performance | sms_sent              | int64    |
| RPT_Active_Inv_Performance | unq_sms_sent          | int64    |
| RPT_Active_Inv_Performance | emails_sent           | int64    |
| RPT_Active_Inv_Performance | unq_emails_sent       | int64    |
| RPT_Active_Inv_Performance | SourceSystem          | string   |
| RPT_Active_Inv_Performance | ClientParent_new      | string   |

---

## Measures

| TableName                  | Measure                            | Expression                                                                                                                                                                                                                                                                                                 |
| -------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RPT_Active_Inv_Performance | Avg Balance                        | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[balances]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                     |
| RPT_Active_Inv_Performance | Call Penetration                   | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[calls]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                        |
| RPT_Active_Inv_Performance | Unq Call Penetration               | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[unq_calls]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                    |
| RPT_Active_Inv_Performance | RPC Call Penetration               | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[rpc_calls]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                    |
| RPT_Active_Inv_Performance | Unq RPC Call Penetration           | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[unq_rpc_calls]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                |
| RPT_Active_Inv_Performance | Letter Penetration                 | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[letters]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                      |
| RPT_Active_Inv_Performance | Unq Letter Penetration             | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[unq_letters]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                  |
| RPT_Active_Inv_Performance | Account Conversion                 | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[unq_payers]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                   |
| RPT_Active_Inv_Performance | Payments per Call                  | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[payments]),SUM(RPT_Active_Inv_Performance[calls])))                                                                                                                                                                                                        |
| RPT_Active_Inv_Performance | Liquidation                        | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[payments]),SUM(RPT_Active_Inv_Performance[balances])))                                                                                                                                                                                                     |
| RPT_Active_Inv_Performance | Gross Unit Yield                   | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[payments]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                     |
| RPT_Active_Inv_Performance | DateRange                          | ```<br><br>VAR RangeStart = Min(RPT_Active_Inv_Performance[rpt_month])<br>VAR RangeEnd = Max(RPT_Active_Inv_Performance[rpt_month])<br>Return<br>CONCATENATE(CONCATENATE(RangeStart," - "),RangeEnd)<br>```                                                                                                |
| RPT_Active_Inv_Performance | SelectedValue                      | SELECTEDVALUE(RPT_Active_Inv_Performance[Month-Year])                                                                                                                                                                                                                                                      |
| RPT_Active_Inv_Performance | Top 10 Clients                     | VAR ClientsbyPayments = RANKX(ALL(RPT_Active_Inv_Performance[clientparent_new]),calculate(SUM(RPT_Active_Inv_Performance[payments])),,DESC,Dense)<br>RETURN<br>IF(ClientsbyPayments <= 'Select Top N Clients'[Select Top N Clients Value] , calculate(SUM(RPT_Active_Inv_Performance[payments])), BLANK()) |
| RPT_Active_Inv_Performance | List DateRange                     | ```<br><br>VAR RangeStart = Min(RPT_Active_Inv_Performance[rpt_month])<br>VAR RangeEnd = Max(RPT_Active_Inv_Performance[rpt_month])<br>Return<br>CONCATENATE(CONCATENATE(format(RangeStart,"MMM-YY")," - "),format(RangeEnd,"MMM-YY"))<br>```                                                              |
| RPT_Active_Inv_Performance | Call Penetration (OB)              | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[calls_ob]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                     |
| RPT_Active_Inv_Performance | Call Penetration (IB)              | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[calls_ib]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                     |
| RPT_Active_Inv_Performance | Unq RPC Call Penetration (IB)      | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[unq_rpc_calls_ib]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                             |
| RPT_Active_Inv_Performance | Unq RPC Call Penetration (OB)      | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[unq_rpc_calls_ob]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                             |
| RPT_Active_Inv_Performance | SMS Penetration                    | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[sms_sent]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                     |
| RPT_Active_Inv_Performance | Unq SMS Penetration                | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[unq_sms_sent]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                 |
| RPT_Active_Inv_Performance | Email Penetration                  | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[emails_sent]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                  |
| RPT_Active_Inv_Performance | Unq Email Penetration              | CALCULATE(DIVIDE(SUM(RPT_Active_Inv_Performance[unq_emails_sent]),SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                              |
| RPT_Active_Inv_Performance | Total Attempts Across all Channels | CALCULATE(SUM(RPT_Active_Inv_Performance[calls])+SUM(RPT_Active_Inv_Performance[sms_sent])+SUM(RPT_Active_Inv_Performance[letters])+SUM(RPT_Active_Inv_Performance[emails_sent]))                                                                                                                          |
| RPT_Active_Inv_Performance | Penetration Across all Channels    | CALCULATE(DIVIDE([Total Attempts Across all Channels],SUM(RPT_Active_Inv_Performance[accounts])))                                                                                                                                                                                                          |

---

## Users

_Add users here._

---

## Point of Contact

analytics@radiusgs.com
