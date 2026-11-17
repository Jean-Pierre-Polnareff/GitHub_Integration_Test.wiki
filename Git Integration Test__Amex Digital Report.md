# Amex Digital Report

---

## Description

_Add report description here._

---

## Pages

_No pages found._

---

## Sources

| TableName | Source Type | Database | Schema | Table |
| --- | --- | --- | --- | --- |
| Amex Letter Description | Hardcoded Embedded Table |  |  |  |
| ClientMapping | SQL Query | DW_MSTR_DM | dbo | DimClient, vw_Amex_ClientCodes_LookupTable, TblClientStreams |
| Definitions | Hardcoded Embedded Table |  |  |  |
| DimClient | SQL | DW_MSTR_DM | dbo | DimClient |
| DimCustomerProduct | SQL Query | DW_MSTR_DM | dbo | DimCustomerProduct, RPT_Amex_ProductType-Product_Mapping |
| DimDate | SQL | DW_MSTR_DM | dbo | DimDate |
| EmailRPT_MonthClientLetter (2) | SQL | CLIENT_ANALYTICS | dbo | RPT_email_daily |
| EmailRPT_MonthClientLetter | SQL | CLIENT_ANALYTICS | dbo | RPT_email_daily |
| Letter Code Mapping | Hardcoded Embedded Table |  |  |  |
| Metrics Data | SQL | DW_MSTR_DM | dbo | Web_Waterfall_Metrics_Data_Client |
| RPT_Active_Inv_Performance | SQL | CLIENT_ANALYTICS | dbo | RPT_Active_Inv_Performance |
| RPT_client_Amex_SMS_V2 | SQL | CLIENT_ANALYTICS | dbo | RPT_client_Amex_SMS_V2 |
| RPT_payment_detail | SQL | CLIENT_ANALYTICS | dbo | RPT_payment_detail |
| SMS_Hour_CT - Time Slot | Hardcoded Embedded Table |  |  |  |
| Sharepoint - Amex ClientIDs Inclusion List | Unknown |  |  |  |
| Web_Waterfall_Visits_by_Source | SQL | CLIENT_ANALYTICS | dbo | Web_Waterfall_Visits_by_Source |
| vw_Amex_ClientCodes_LookupTable | SQL | client_analytics | dbo | vw_Amex_ClientCodes_LookupTable |

---

## DAX Tables

| TableName | Expression |
| --- | --- |
| Parameter | { ("Total", NAMEOF('Web_Waterfall_Visits_by_Source'[Total]), 0), ("Email", NAMEOF('Web_Waterfall_Visits_by_Source'[Email]), 1), ("Portal", NAMEOF('Web_Waterfall_Visits_by_Source'[Portal]), 2) } |
| Select Top N Clients | GENERATESERIES(0, 50, 1) |

---

## Data Model

```mermaid
erDiagram
    Amex_Letter_Description["Amex Letter Description"]
    ClientMapping["ClientMapping"]
    Definitions["Definitions"]
    DimClient["DimClient"] {
        string ClientId PK
        int64 KeyClient PK
    }
    DimCustomerProduct["DimCustomerProduct"]
    DimDate["DimDate"] {
        dateTime CalendarDate PK
    }
    EmailRPT_MonthClientLetter__2["EmailRPT_MonthClientLetter (2)"] {
        string clientid FK
    }
    EmailRPT_MonthClientLetter["EmailRPT_MonthClientLetter"] {
        string clientid FK
    }
    Letter_Code_Mapping["Letter Code Mapping"]
    Metrics_Data["Metrics Data"] {
        string ClientId FK
    }
    Parameter["Parameter"]
    RPT_Active_Inv_Performance["RPT_Active_Inv_Performance"]
    RPT_client_Amex_SMS_V2["RPT_client_Amex_SMS_V2"] {
        int64 KeyClient FK
        int64 sms_hour_CT FK
    }
    RPT_payment_detail["RPT_payment_detail"] {
        string CLIENT_ID FK
        dateTime pymt_date FK
    }
    SMS_Hour_CT___Time_Slot["SMS_Hour_CT - Time Slot"] {
        int64 SMS_Hour_CT PK
    }
    Select_Top_N_Clients["Select Top N Clients"]
    Sharepoint___Amex_ClientIDs_Inclusion_List["Sharepoint - Amex ClientIDs Inclusion List"]
    Web_Waterfall_Visits_by_Source["Web_Waterfall_Visits_by_Source"] {
        dateTime CapturedDate FK
        string ClientId FK
    }
    vw_Amex_ClientCodes_LookupTable["vw_Amex_ClientCodes_LookupTable"] {
        string ClientCode PK
    }
    RPT_client_Amex_SMS_V2 }o--|| DimClient : "KeyClient → KeyClient"
    RPT_client_Amex_SMS_V2 }o--|| SMS_Hour_CT___Time_Slot : "sms_hour_CT → SMS_Hour_CT"
    EmailRPT_MonthClientLetter }o--|| vw_Amex_ClientCodes_LookupTable : "clientid → ClientCode"
    EmailRPT_MonthClientLetter__2 }o--|| vw_Amex_ClientCodes_LookupTable : "clientid → ClientCode"
    Metrics_Data }o--|| vw_Amex_ClientCodes_LookupTable : "ClientId → ClientCode"
    DimClient ||--|| vw_Amex_ClientCodes_LookupTable : "ClientId ⇄ ClientCode"
    Web_Waterfall_Visits_by_Source }o--|| DimDate : "CapturedDate → CalendarDate"
    RPT_payment_detail }o--|| DimDate : "pymt_date → CalendarDate"
    RPT_payment_detail }o--|| vw_Amex_ClientCodes_LookupTable : "CLIENT_ID → ClientCode"
    Web_Waterfall_Visits_by_Source }o--|| vw_Amex_ClientCodes_LookupTable : "ClientId → ClientCode"
```

_Solid line = active relationship, dashed = inactive. → single-direction filter, ⇄ bidirectional filter. Only key columns used in relationships are shown; see Schema for all columns._

### Relationships

| From Table | From Column | To Table | To Column | Cardinality | Cross Filter | Active |
| --- | --- | --- | --- | --- | --- | --- |
| RPT_client_Amex_SMS_V2 | KeyClient | DimClient | KeyClient | *:1 | Single | Yes |
| RPT_client_Amex_SMS_V2 | sms_hour_CT | SMS_Hour_CT - Time Slot | SMS_Hour_CT | *:1 | Single | Yes |
| EmailRPT_MonthClientLetter | clientid | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1 | Single | Yes |
| EmailRPT_MonthClientLetter (2) | clientid | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1 | Single | Yes |
| Metrics Data | ClientId | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1 | Single | Yes |
| DimClient | ClientId | vw_Amex_ClientCodes_LookupTable | ClientCode | 1:1 | Both | Yes |
| Web_Waterfall_Visits_by_Source | CapturedDate | DimDate | CalendarDate | *:1 | Single | Yes |
| RPT_payment_detail | pymt_date | DimDate | CalendarDate | *:1 | Single | Yes |
| RPT_payment_detail | CLIENT_ID | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1 | Single | Yes |
| Web_Waterfall_Visits_by_Source | ClientId | vw_Amex_ClientCodes_LookupTable | ClientCode | *:1 | Single | Yes |

---

## Schema

| TableName | Column | DataType |
| --- | --- | --- |
| Amex Letter Description | Letter Code | string |
| Amex Letter Description | Description | string |
| ClientMapping | ClientId | string |
| ClientMapping | ClientParent | string |
| ClientMapping | ClientStreamId | string |
| ClientMapping | ClientStream | string |
| ClientMapping | SourceSystem | string |
| Definitions | Table | string |
| Definitions | Field | string |
| Definitions | Definition | string |
| Definitions | Order | int64 |
| DimClient | KeyClient | int64 |
| DimClient | KeyETLAuditHistory | int64 |
| DimClient | ClientId | string |
| DimClient | SourceSystem | string |
| DimClient | ClientParent | string |
| DimClient | ClientStreamId | string |
| DimClient | ClientStream | string |
| DimClient | Age | dateTime |
| DimClient | PaperType | string |
| DimClient | PaperTypeGrouping | string |
| DimClient | SIFPercent | int64 |
| DimClient | Commission | string |
| DimClient | RecallPeriod | string |
| DimClient | LocationWorked | string |
| DimClient | ClientClass | string |
| DimClient | ClientClassDescription | string |
| DimClient | InsertDate | dateTime |
| DimClient | UpdateDate | dateTime |
| DimClient | Site | string |
| DimClient | ClientSegmentationGroup | string |
| DimClient | IsDebtBuyer | string |
| DimClient | ClientParentGroup | string |
| DimCustomerProduct | CustomerId | string |
| DimCustomerProduct | SourceSystem | string |
| DimCustomerProduct | Clientid | string |
| DimCustomerProduct | ProductType | string |
| DimCustomerProduct | Product | string |
| DimDate | KeyDate | int64 |
| DimDate | CalendarDate | dateTime |
| DimDate | WeekId | int64 |
| DimDate | MonthId | int64 |
| DimDate | QuarterId | int64 |
| DimDate | YearId | int64 |
| DimDate | MonthYear | string |
| DimDate | WeekNumber | int64 |
| DimDate | WeekDay | string |
| DimDate | WeekDate | dateTime |
| DimDate | WeekEndDate | dateTime |
| DimDate | MonthDate | dateTime |
| DimDate | MonthEndDate | dateTime |
| DimDate | QuarterDate | dateTime |
| DimDate | QuarterEndDate | dateTime |
| DimDate | YearDate | dateTime |
| DimDate | YearEndDate | dateTime |
| DimDate | HolidayName | string |
| DimDate | IsMajorHoliday | int64 |
| DimDate | IsWeekday | int64 |
| DimDate | IsBusinessDay | int64 |
| DimDate | Month-Year |  |
| EmailRPT_MonthClientLetter (2) | LTR | string |
| EmailRPT_MonthClientLetter (2) | EMAIL HEADER / SUBJECT LINE | string |
| EmailRPT_MonthClientLetter (2) | EMAIL TYPE (Offer, Reminder, Service, IDL No SIF) | string |
| EmailRPT_MonthClientLetter (2) | Sent | double |
| EmailRPT_MonthClientLetter (2) | Opened | double |
| EmailRPT_MonthClientLetter (2) | Clicks | double |
| EmailRPT_MonthClientLetter (2) | Delivered | double |
| EmailRPT_MonthClientLetter (2) | Description | string |
| EmailRPT_MonthClientLetter (2) | clientid | string |
| EmailRPT_MonthClientLetter (2) | crm | string |
| EmailRPT_MonthClientLetter (2) | ClientParent | string |
| EmailRPT_MonthClientLetter (2) | ClientStreamId | string |
| EmailRPT_MonthClientLetter (2) | ClientStream | string |
| EmailRPT_MonthClientLetter (2) | Month Date | dateTime |
| EmailRPT_MonthClientLetter | client | string |
| EmailRPT_MonthClientLetter | LTR | string |
| EmailRPT_MonthClientLetter | requested | int64 |
| EmailRPT_MonthClientLetter | whitelist_scrubbed | int64 |
| EmailRPT_MonthClientLetter | optout_scrubbed | int64 |
| EmailRPT_MonthClientLetter | invalid_email_scrubbed | int64 |
| EmailRPT_MonthClientLetter | sent | int64 |
| EmailRPT_MonthClientLetter | bounced | int64 |
| EmailRPT_MonthClientLetter | delivered | int64 |
| EmailRPT_MonthClientLetter | unq_opens | int64 |
| EmailRPT_MonthClientLetter | optouts | int64 |
| EmailRPT_MonthClientLetter | marked_as_spam | int64 |
| EmailRPT_MonthClientLetter | clicks | int64 |
| EmailRPT_MonthClientLetter | payers | int64 |
| EmailRPT_MonthClientLetter | payments | double |
| EmailRPT_MonthClientLetter | Month-Year |  |
| EmailRPT_MonthClientLetter | send_date | dateTime |
| EmailRPT_MonthClientLetter | YYYYMM |  |
| EmailRPT_MonthClientLetter | crm | string |
| EmailRPT_MonthClientLetter | email_domain | string |
| EmailRPT_MonthClientLetter | Month Date |  |
| EmailRPT_MonthClientLetter | clientid | string |
| EmailRPT_MonthClientLetter | ClientParent | string |
| EmailRPT_MonthClientLetter | ClientStreamId | string |
| EmailRPT_MonthClientLetter | ClientStream | string |
| EmailRPT_MonthClientLetter | EMAIL TYPE (Offer, Reminder, Service, IDL No SIF) | string |
| EmailRPT_MonthClientLetter | EMAIL HEADER / SUBJECT LINE | string |
| EmailRPT_MonthClientLetter | Peer Group |  |
| EmailRPT_MonthClientLetter | Description | string |
| EmailRPT_MonthClientLetter | total_opens | int64 |
| EmailRPT_MonthClientLetter | SendDomain | string |
| EmailRPT_MonthClientLetter | OfficeID | string |
| EmailRPT_MonthClientLetter | CustomerState | string |
| Letter Code Mapping | EMAIL CODE | string |
| Letter Code Mapping | EMAIL TYPE (Offer, Reminder, Service, IDL No SIF) | string |
| Letter Code Mapping | EMAIL HEADER / SUBJECT LINE | string |
| Letter Code Mapping | Client | string |
| Letter Code Mapping | Description | string |
| Letter Code Mapping | Old/New Design | string |
| Metrics Data | Key | string |
| Metrics Data | Payments | double |
| Metrics Data | CRM | string |
| Metrics Data | ClientStreamId | string |
| Metrics Data | ClientStream | string |
| Metrics Data | Key (groups) |  |
| Metrics Data | Month-Year |  |
| Metrics Data | YYYYMM |  |
| Metrics Data | Month Date | dateTime |
| Metrics Data | Count | int64 |
| Metrics Data | ClientId | string |
| Metrics Data | ClientParent | string |
| Metrics Data | Peer Group |  |
| Metrics Data | accounts | double |
| RPT_Active_Inv_Performance | rpt_month | dateTime |
| RPT_Active_Inv_Performance | ClientId | string |
| RPT_Active_Inv_Performance | accounts | double |
| RPT_Active_Inv_Performance | CRM | string |
| RPT_Active_Inv_Performance | Pseudo_Key | string |
| RPT_client_Amex_SMS_V2 | Day Name | string |
| RPT_client_Amex_SMS_V2 | Month-Year |  |
| RPT_client_Amex_SMS_V2 | YYYYMM |  |
| RPT_client_Amex_SMS_V2 | sms_date | dateTime |
| RPT_client_Amex_SMS_V2 | sms_delivered | int64 |
| RPT_client_Amex_SMS_V2 | sms_failed | int64 |
| RPT_client_Amex_SMS_V2 | sms_stopped | int64 |
| RPT_client_Amex_SMS_V2 | call_connects | int64 |
| RPT_client_Amex_SMS_V2 | call_rpcs | int64 |
| RPT_client_Amex_SMS_V2 | call_promises | int64 |
| RPT_client_Amex_SMS_V2 | conversions | int64 |
| RPT_client_Amex_SMS_V2 | conversion_dollars | double |
| RPT_client_Amex_SMS_V2 | future_promise_dollars | double |
| RPT_client_Amex_SMS_V2 | InsertDate | dateTime |
| RPT_client_Amex_SMS_V2 | KeyClient | int64 |
| RPT_client_Amex_SMS_V2 | KeySourceSystem | int64 |
| RPT_client_Amex_SMS_V2 | sms_hour_CT | int64 |
| RPT_client_Amex_SMS_V2 | ClientId | string |
| RPT_client_Amex_SMS_V2 | SourceSystem | string |
| RPT_client_Amex_SMS_V2 | ClientParent | string |
| RPT_client_Amex_SMS_V2 | ClientStreamId | string |
| RPT_client_Amex_SMS_V2 | ClientStream | string |
| RPT_client_Amex_SMS_V2 | Day of Week | string |
| RPT_client_Amex_SMS_V2 | Time Slot | string |
| RPT_payment_detail | crm | string |
| RPT_payment_detail | pymt_date | dateTime |
| RPT_payment_detail | client_parent | string |
| RPT_payment_detail | Client_Stream | string |
| RPT_payment_detail | CLIENT_ID | string |
| RPT_payment_detail | total_collections | double |
| RPT_payment_detail | ClientParent | string |
| RPT_payment_detail | ClientStreamId | string |
| RPT_payment_detail | ClientStream | string |
| RPT_payment_detail | LP | string |
| RPT_payment_detail | Segment | string |
| RPT_payment_detail | Custom | string |
| SMS_Hour_CT - Time Slot | SMS_Hour_CT | int64 |
| SMS_Hour_CT - Time Slot | Time Slot | string |
| Sharepoint - Amex ClientIDs Inclusion List | LP | string |
| Sharepoint - Amex ClientIDs Inclusion List | Segment | string |
| Web_Waterfall_Visits_by_Source | CapturedDate | dateTime |
| Web_Waterfall_Visits_by_Source | KeySourceSystem | int64 |
| Web_Waterfall_Visits_by_Source | ClientId | string |
| Web_Waterfall_Visits_by_Source | Campaign | string |
| Web_Waterfall_Visits_by_Source | Sessions_or_Visits | int64 |
| Web_Waterfall_Visits_by_Source | Payments | double |
| Web_Waterfall_Visits_by_Source | Campaign_Order | int64 |
| Web_Waterfall_Visits_by_Source | CRM | string |
| Web_Waterfall_Visits_by_Source | ClientParent | string |
| Web_Waterfall_Visits_by_Source | ClientStreamId | string |
| Web_Waterfall_Visits_by_Source | ClientStream | string |
| Web_Waterfall_Visits_by_Source | Logins | int64 |
| Web_Waterfall_Visits_by_Source | Logins_Failed | int64 |
| Web_Waterfall_Visits_by_Source | Payment_Succeed | int64 |
| Web_Waterfall_Visits_by_Source | Payment_Processing | int64 |
| Web_Waterfall_Visits_by_Source | LP | string |
| Web_Waterfall_Visits_by_Source | Segment | string |
| Web_Waterfall_Visits_by_Source | Custom | string |
| vw_Amex_ClientCodes_LookupTable | ClientCode | string |
| vw_Amex_ClientCodes_LookupTable | StandardParentCode | string |
| vw_Amex_ClientCodes_LookupTable | Description | string |
| vw_Amex_ClientCodes_LookupTable | FirstPartyFlag | boolean |
| vw_Amex_ClientCodes_LookupTable | amex_segment | string |
| vw_Amex_ClientCodes_LookupTable | Amex Segment | string |
| vw_Amex_ClientCodes_LookupTable | Amex Segment Group | string |

---

## Measures

| TableName | Measure | Expression |
| --- | --- | --- |
| EmailRPT_MonthClientLetter (2) | Open % | CALCULATE(DIVIDE(sum('EmailRPT_MonthClientLetter (2)'[Opened]), SUM('EmailRPT_MonthClientLetter (2)'[Delivered]))) |
| EmailRPT_MonthClientLetter (2) | Click % | CALCULATE(DIVIDE(sum('EmailRPT_MonthClientLetter (2)'[clicks]), SUM('EmailRPT_MonthClientLetter (2)'[Opened]))) |
| EmailRPT_MonthClientLetter (2) | End of Date Range | ---VAR PrevEOM = EOMONTH(TODAY() ,-1) VAR StartDate = MIN('EmailRPT_MonthClientLetter (2)'[Month Date]) ---VAR stndrdth = IF(DAY(PrevEOM ) = 31 , "st", "th") VAR EndDate = EOMONTH(MAX('EmailRPT_MonthClientLetter (2)'[Month Date]),0) Return "Date Range: " & StartDate & " to " & EndDate & ". Threshold for Top Calculation: Average 100 emails sent per month." |
| EmailRPT_MonthClientLetter (2) | Sends Per Month per LTR | VAR SelectedMonths = CALCULATETABLE(VALUES('EmailRPT_MonthClientLetter (2)'[Month Date]), ALLSELECTED('EmailRPT_MonthClientLetter (2)'[Month Date])) VAR No_of_Months = COUNTROWS(SelectedMonths) RETURN DIVIDE( CALCULATE( SUM('EmailRPT_MonthClientLetter (2)'[sent]), ALLEXCEPT('EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR], 'EmailRPT_MonthClientLetter (2)'[clientid]), 'EmailRPT_MonthClientLetter (2)'[Month Date] IN SelectedMonths ) , No_of_Months ) |
| EmailRPT_MonthClientLetter (2) | Sends Per Month with Min 100 Sends | VAR LTRsToSendMonths = ADDCOLUMNS( SUMMARIZE( 'EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR], 'EmailRPT_MonthClientLetter (2)'[Month Date] ), "SendsPerMonth", CALCULATE( SUM('EmailRPT_MonthClientLetter (2)'[sent]), ALLEXCEPT('EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR]), 'EmailRPT_MonthClientLetter (2)'[Month Date] IN VALUES('EmailRPT_MonthClientLetter (2)'[Month Date]) ) ) RETURN CALCULATE( MAXX( FILTER( TOPN(3, LTRsToSendMonths, [SendsPerMonth], DESC), [SendsPerMonth] >= 100 ), [SendsPerMonth] ), ALLEXCEPT('EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR]) ) |
| EmailRPT_MonthClientLetter (2) | Click% with Sends Per Month with Min 100 Sends | VAR SelectedMonths = CALCULATETABLE(VALUES('EmailRPT_MonthClientLetter (2)'[Month Date]), ALLSELECTED('EmailRPT_MonthClientLetter (2)'[Month Date])) VAR No_of_Months = COUNTROWS(SelectedMonths) VAR LTRsToSendMonths = ADDCOLUMNS( SUMMARIZE( 'EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR] --,'EmailRPT_MonthClientLetter (2)'[Month Date] ), "SendsPerMonth", DIVIDE( CALCULATE( SUM('EmailRPT_MonthClientLetter (2)'[sent]), ALLEXCEPT('EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR], 'EmailRPT_MonthClientLetter (2)'[clientid]), 'EmailRPT_MonthClientLetter (2)'[Month Date] IN SelectedMonths ) , No_of_Months ) , "ClickRate", [Click %]  ) RETURN CALCULATE( MAXX( FILTER( TOPN(3, LTRsToSendMonths, [ClickRate], DESC), [SendsPerMonth] >= 100 ), [ClickRate] ), ALLEXCEPT('EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR]) ) |
| EmailRPT_MonthClientLetter (2) | Open% with Sends Per Month with Min 100 Sends | VAR SelectedMonths = CALCULATETABLE(VALUES('EmailRPT_MonthClientLetter (2)'[Month Date]), ALLSELECTED('EmailRPT_MonthClientLetter (2)'[Month Date])) VAR No_of_Months = COUNTROWS(SelectedMonths) VAR LTRsToSendMonths = ADDCOLUMNS( SUMMARIZE( 'EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR] --,'EmailRPT_MonthClientLetter (2)'[Month Date] ), "SendsPerMonth", DIVIDE( CALCULATE( SUM('EmailRPT_MonthClientLetter (2)'[sent]), ALLEXCEPT('EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR], 'EmailRPT_MonthClientLetter (2)'[clientid]), 'EmailRPT_MonthClientLetter (2)'[Month Date] IN SelectedMonths ) , No_of_Months ) , "OpenRate", [Open %]  ) RETURN CALCULATE( MAXX( FILTER( TOPN(3, LTRsToSendMonths, [OpenRate], DESC), [SendsPerMonth] >= 100 ) , [OpenRate] ), ALLEXCEPT('EmailRPT_MonthClientLetter (2)', 'EmailRPT_MonthClientLetter (2)'[LTR]) ) |
| EmailRPT_MonthClientLetter | Bounce Rate | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[bounced])),CALCULATE(SUM(EmailRPT_MonthClientLetter[sent]))) |
| EmailRPT_MonthClientLetter | Delivered Rate | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered])),CALCULATE(SUM(EmailRPT_MonthClientLetter[sent]))) |
| EmailRPT_MonthClientLetter | Open Rate | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[unq_opens])),CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered]))) |
| EmailRPT_MonthClientLetter | Optout Rate | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[optouts])),CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered]))) |
| EmailRPT_MonthClientLetter | Spam Rate | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[marked_as_spam])),CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered]))) |
| EmailRPT_MonthClientLetter | Click Rate | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[clicks])),CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered]))) |
| EmailRPT_MonthClientLetter | Pay Rate | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[payers])),CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered]))) |
| EmailRPT_MonthClientLetter | <span>$</span> per Delivered | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[payments])),CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered]))) |
| EmailRPT_MonthClientLetter | Scrub Rate | VAR invalidemailscrubbed = Calculate(sum(EmailRPT_MonthClientLetter[invalid_email_scrubbed])) VAR optoutscrubbed = CALCULATE(SUM(EmailRPT_MonthClientLetter[optout_scrubbed])) VAR whitelistscrubbed = CALCULATE(SUM(EmailRPT_MonthClientLetter[whitelist_scrubbed])) VAR requested = CALCULATE(SUM(EmailRPT_MonthClientLetter[requested])) RETURN CALCULATE((invalidemailscrubbed + optoutscrubbed + whitelistscrubbed)/requested) |
| EmailRPT_MonthClientLetter | TopN+Others | VAR ClientbySent = RANKX(ALL(EmailRPT_MonthClientLetter[client]),calculate(SUM(EmailRPT_MonthClientLetter[sent])),,DESC,Dense) RETURN IF(ClientbySent <= 'Select Top N Clients'[Select Top N Clients Value] , calculate(SUM(EmailRPT_MonthClientLetter[sent])), BLANK()) |
| EmailRPT_MonthClientLetter | Top10+Other Click Rate by Email Subject | VAR EmailSubjectsbyClickRate = CALCULATE(RANKX(ALL(EmailRPT_MonthClientLetter[LTR]),calculate([Click Rate]),,DESC,Dense)) RETURN IF( EmailSubjectsbyClickRate <= 3 , calculate([Click Rate]), BLANK()) ----IF(EmailSubjectsbyClickRate <= 'Select Top N Clients'[Select Top N Clients Value] , calculate([Click Rate]), BLANK()) |
| EmailRPT_MonthClientLetter | Top10+Other Opened by Email Subject | VAR EmailSubjectsbyOpened = CALCULATE(RANKX(ALL(EmailRPT_MonthClientLetter[LTR]),calculate([Open Rate]),,DESC,Dense)) RETURN IF(EmailSubjectsbyOpened <= 3 , calculate([Open Rate]), BLANK()) ----IF(EmailSubjectsbyOpened <= 'Select Top N Clients'[Select Top N Clients Value] , calculate([Open Rate]), BLANK()) |
| EmailRPT_MonthClientLetter | Email DateRange | VAR RangeStart = Min(EmailRPT_MonthClientLetter[send_date]) VAR RangeEnd = Max(EmailRPT_MonthClientLetter[send_date]) Return CONCATENATE(CONCATENATE(RangeStart," - "),RangeEnd) |
| EmailRPT_MonthClientLetter | Top10+Other Open Rate by Email Type Offer | VAR EmailSubjectsbyOpenRate = CALCULATE(RANKX(ALL(EmailRPT_MonthClientLetter[EMAIL HEADER / SUBJECT LINE]),calculate([Open Rate],ALL(EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]),EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]= "Offer"),,DESC,Dense)) RETURN IF(EmailSubjectsbyOpenRate <= 3 , calculate([Open Rate],ALL(EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]),EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]= "Offer"), BLANK()) ----IF(EmailSubjectsbyOpenRate <= 'Select Top N Clients'[Select Top N Clients Value] , calculate([Open Rate]), BLANK()) |
| EmailRPT_MonthClientLetter | Top10+Other Open Rate by Email Type Reminder | VAR EmailSubjectsbyOpenRate = CALCULATE(RANKX(ALL(EmailRPT_MonthClientLetter[EMAIL HEADER / SUBJECT LINE]),calculate([Open Rate],ALL(EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]),EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]= "Reminder"),,DESC,Dense)) RETURN IF(EmailSubjectsbyOpenRate <= 3 , calculate([Open Rate],ALL(EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]),EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]= "Reminder"), BLANK()) ----IF(EmailSubjectsbyOpenRate <= 'Select Top N Clients'[Select Top N Clients Value] , calculate([Open Rate]), BLANK()) |
| EmailRPT_MonthClientLetter | Top10+Other Open Rate by Email Type Service | VAR EmailSubjectsbyOpenRate = CALCULATE(RANKX(ALL(EmailRPT_MonthClientLetter[EMAIL HEADER / SUBJECT LINE]),calculate([Open Rate],ALL(EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]),EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]= "Service"),,DESC,Dense)) RETURN IF(EmailSubjectsbyOpenRate <= 2 , calculate([Open Rate],ALL(EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]),EmailRPT_MonthClientLetter[EMAIL TYPE (Offer, Reminder, Service, IDL No SIF)]= "Service"), BLANK()) ----IF(EmailSubjectsbyOpenRate <= 'Select Top N Clients'[Select Top N Clients Value] , calculate([Open Rate]), BLANK()) |
| EmailRPT_MonthClientLetter | Click through Rate | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[clicks])),CALCULATE(SUM(EmailRPT_MonthClientLetter[unq_opens]))) |
| EmailRPT_MonthClientLetter | Conversion % (Payers per Clicked) | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[payers])),CALCULATE(SUM(EmailRPT_MonthClientLetter[clicks]))) |
| EmailRPT_MonthClientLetter | Average Payment (Payment<span>$</span> per Payers) | DIVIDE(CALCULATE(SUM(EmailRPT_MonthClientLetter[payments])),CALCULATE(SUM(EmailRPT_MonthClientLetter[payers]))) |
| EmailRPT_MonthClientLetter | IsAverage 100 sends per month | VAR countofmonths = CALCULATE(DISTINCTCOUNT(EmailRPT_MonthClientLetter[Month-Year])) VAR NumberofSends = CALCULATE(SUM(EmailRPT_MonthClientLetter[sent])) RETURN IF(CALCULATE(DIVIDE(NumberofSends,countofmonths ), ALLEXCEPT(EmailRPT_MonthClientLetter,EmailRPT_MonthClientLetter[LTR])) >= 100 , "Yes","No") |
| EmailRPT_MonthClientLetter | No. of Months Selected | DISTINCTCOUNT(EmailRPT_MonthClientLetter[Month-Year]) |
| EmailRPT_MonthClientLetter | Peer Group Open Rate | CALCULATE([Open Rate], ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| EmailRPT_MonthClientLetter | Peer Group Click through Rate | CALCULATE([Click through Rate], ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| EmailRPT_MonthClientLetter | Peer Group Conversion % (Payers per Clicked) | CALCULATE([Conversion % (Payers per Clicked)], ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| EmailRPT_MonthClientLetter | Peer Group Average Payment (Payment<span>$</span> per Payers) | CALCULATE([Average Payment (Payment<span>$</span> per Payers)], ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| EmailRPT_MonthClientLetter | AXP Average Payment (Payment<span>$</span> per Payers) | CALCULATE([Average Payment (Payment<span>$</span> per Payers)], ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | AXP Click through Rate | CALCULATE([Click through Rate], ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | AXP Conversion % (Payers per Clicked) | CALCULATE([Conversion % (Payers per Clicked)], ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | AXP Open Rate | CALCULATE([Open Rate], ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | AXP Opened | CALCULATE(SUM(EmailRPT_MonthClientLetter[unq_opens]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | AXP Delivered | CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | AXP Clicks | CALCULATE(SUM(EmailRPT_MonthClientLetter[clicks]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | AXP Payers | CALCULATE(SUM(EmailRPT_MonthClientLetter[payers]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | AXP Payment <span>$</span> | CALCULATE(SUM(EmailRPT_MonthClientLetter[payments]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "AXP") |
| EmailRPT_MonthClientLetter | Peer Group Clicks | CALCULATE(SUM(EmailRPT_MonthClientLetter[clicks]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| EmailRPT_MonthClientLetter | Peer Group Opened | CALCULATE(SUM(EmailRPT_MonthClientLetter[unq_opens]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| EmailRPT_MonthClientLetter | Peer Group Payers | CALCULATE(SUM(EmailRPT_MonthClientLetter[payers]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| EmailRPT_MonthClientLetter | Peer Group Delivered | CALCULATE(SUM(EmailRPT_MonthClientLetter[delivered]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| EmailRPT_MonthClientLetter | Peer Group Payment <span>$</span> | CALCULATE(SUM(EmailRPT_MonthClientLetter[payments]), ALL('emailRPT_Monthclientletter'[peer group]),'emailRPT_Monthclientletter'[peer group] = "Peer Group") |
| Metrics Data | Hits | CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key (groups)]="Reference Number Entered (A)" \|\| 'Metrics Data'[Key]="frictionless_login" \|\| 'Metrics Data'[Key]="Spanish_portal_login" ) |
| Metrics Data | Login % | DIVIDE(CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key]="pin_login_succeeded" \|\| 'Metrics Data'[Key]="frictionless_login" \|\| 'Metrics Data'[Key]="alt_pin_login_succeeded"\|\| 'Metrics Data'[Key]="dob_login_succeeded"  \|\| 'Metrics Data'[Key]="ssn_login_succeeded"   \|\| 'Metrics Data'[Key]="Spanish_portal_login"),CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key (groups)]="Reference Number Entered (A)" \|\| 'Metrics Data'[Key]="frictionless_login"   \|\| 'Metrics Data'[Key]="Spanish_portal_login")) |
| Metrics Data | Conversion % | DIVIDE(CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key (groups)]="Payment Method"),CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key]="pin_login_succeeded" \|\| 'Metrics Data'[Key]="frictionless_login" \|\| 'Metrics Data'[Key]="alt_pin_login_succeeded" \|\| 'Metrics Data'[Key]="dob_login_succeeded"  \|\| 'Metrics Data'[Key]="ssn_login_succeeded"   \|\| 'Metrics Data'[Key]="Spanish_portal_login")) |
| Metrics Data | Average Payment | VAR No_of_Payments = CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key (groups)]="Payment Method") VAR Payment_dollars = CALCULATE(SUM('Metrics Data'[Payments])) RETURN CALCULATE(DIVIDE(Payment_dollars,No_of_Payments)) |
| Metrics Data | Hits per Active | CALCULATE(DIVIDE([Hits], [Accounts for single Key])) |
| Metrics Data | Peer Group Average Payment | CALCULATE([Average Payment], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| Metrics Data | Peer Group Conversion % | CALCULATE([Conversion %], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| Metrics Data | Peer Group Hits per Active | CALCULATE([Hits per Active], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| Metrics Data | Peer Group Login % | CALCULATE([Login %], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| Metrics Data | AXP Average Payment | CALCULATE([Average Payment], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | AXP Conversion % | CALCULATE([Conversion %], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | AXP Hits per Active | CALCULATE([Hits per Active], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | AXP Login % | CALCULATE([Login %], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | Accounts for single Key | CALCULATE(SUM('Metrics Data'[accounts]) ---,ALL('Metrics Data' [key] ),'Metrics Data' [key] = "Reference Number Entered" ) |
| Metrics Data | Login2 % | DIVIDE(CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key]="pin_login_succeeded" \|\| 'Metrics Data'[Key]="frictionless_login" \|\| 'Metrics Data'[Key]="alt_pin_login_succeeded"\|\| 'Metrics Data'[Key]="dob_login_succeeded"  \|\| 'Metrics Data'[Key]="ssn_login_succeeded"   \|\| 'Metrics Data'[Key]="Spanish_portal_login" ),CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key (groups)]="Reference Number Entered (A)" \|\| 'Metrics Data'[Key]="frictionless_login"   \|\| 'Metrics Data'[Key]="Spanish_portal_login")) |
| Metrics Data | Hits2 | CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]), ---'Metrics Data'[Key (groups)]="Reference Number Entered (A)" ) 'Metrics Data'[Key (groups)]="Reference Number Entered (A)" \|\| 'Metrics Data'[Key]="frictionless_login" \|\| 'Metrics Data'[Key]="Spanish_portal_login" ) |
| Metrics Data | Conversion2 % | DIVIDE(CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key (groups)]="Payment Method"),CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key]="pin_login_succeeded" \|\| 'Metrics Data'[Key]="frictionless_login" \|\| 'Metrics Data'[Key]="alt_pin_login_succeeded" \|\| 'Metrics Data'[Key]="dob_login_succeeded"  \|\| 'Metrics Data'[Key]="ssn_login_succeeded"   \|\| 'Metrics Data'[Key]="Spanish_portal_login")) |
| Metrics Data | AXP Hits | CALCULATE([Hits], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | AXP Accounts for single Key | CALCULATE([Accounts for single Key], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | Logins | CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key]="pin_login_succeeded" \|\| 'Metrics Data'[Key]="frictionless_login" \|\| 'Metrics Data'[Key]="alt_pin_login_succeeded"\|\| 'Metrics Data'[Key]="dob_login_succeeded"  \|\| 'Metrics Data'[Key]="ssn_login_succeeded"   \|\| 'Metrics Data'[Key]="Spanish_portal_login") |
| Metrics Data | AXP Logins | CALCULATE([Logins], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | Payment # | CALCULATE(SUM('Metrics Data'[Count]),ALL('Metrics Data'[Key (groups)]),'Metrics Data'[Key (groups)]="Payment Method") |
| Metrics Data | AXP Payment # | CALCULATE([Payment #], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | AXP Payments <span>$</span> | CALCULATE(SUM('Metrics Data'[Payments]), ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "AXP") |
| Metrics Data | Peer Group Hits | CALCULATE([Hits], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| Metrics Data | Peer Group Logins | CALCULATE([Logins], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| Metrics Data | Peer Group Payment # | CALCULATE([Payment #], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| Metrics Data | Peer Group Payments <span>$</span> | CALCULATE(SUM('Metrics Data'[Payments]), ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| Metrics Data | Peer Group Accounts for single Key | CALCULATE([Accounts for single Key], ALL('Metrics Data'[peer group]),'Metrics Data'[peer group] = "Peer Group") |
| RPT_client_Amex_SMS_V2 | Connect % | Calculate(DIVIDE(SUM(RPT_client_Amex_SMS_V2[call_connects]), SUM(RPT_client_Amex_SMS_V2[sms_delivered]))) |
| RPT_client_Amex_SMS_V2 | Conversion % (SMS) | CALCULATE(DIVIDE(SUM(RPT_client_Amex_SMS_V2[conversions]), SUM(RPT_client_Amex_SMS_V2[call_rpcs]))) |
| RPT_client_Amex_SMS_V2 | Delivered % | Calculate(DIVIDE(SUM(RPT_client_Amex_SMS_V2[sms_delivered]), SUM(RPT_client_Amex_SMS_V2[sms_delivered]) + SUM(RPT_client_Amex_SMS_V2[sms_failed]))) |
| RPT_client_Amex_SMS_V2 | Failed % | Calculate(DIVIDE(SUM(RPT_client_Amex_SMS_V2[sms_failed]), SUM(RPT_client_Amex_SMS_V2[sms_delivered]) + SUM(RPT_client_Amex_SMS_V2[sms_failed]))) |
| RPT_client_Amex_SMS_V2 | Opt Out % | CALCULATE(DIVIDE(SUM(RPT_client_Amex_SMS_V2[sms_stopped]), SUM(RPT_client_Amex_SMS_V2[sms_delivered]))) |
| RPT_client_Amex_SMS_V2 | Promise % | Calculate(DIVIDE(SUM(RPT_client_Amex_SMS_V2[call_promises]), SUM(RPT_client_Amex_SMS_V2[call_rpcs]))) |
| RPT_client_Amex_SMS_V2 | RPC % | CALCULATE(DIVIDE(SUM(RPT_client_Amex_SMS_V2[call_rpcs]), SUM(RPT_client_Amex_SMS_V2[call_connects]))) |
| RPT_client_Amex_SMS_V2 | Sent | CALCULATE(SUM(RPT_client_Amex_SMS_V2[sms_failed]) + SUM(RPT_client_Amex_SMS_V2[sms_delivered])) |
| Select Top N Clients | Select Top N Clients Value | SELECTEDVALUE('Select Top N Clients'[Select Top N Clients], 10) |
| Sharepoint - Amex ClientIDs Inclusion List | CommaSeparatedList | "**Client IDs included into data: " & CONCATENATEX ( VALUES ( 'Sharepoint - Amex ClientIDs Inclusion List'[LP] ),  -- Get distinct values 'Sharepoint - Amex ClientIDs Inclusion List'[LP],             -- Column to concatenate ", ",                            -- Separator 'Sharepoint - Amex ClientIDs Inclusion List'[LP],              -- Optional: Order by column ASC ) & "." |
| Web_Waterfall_Visits_by_Source | Email | VAR Email_Pay = CALCULATE( SUM(Web_Waterfall_Visits_by_Source[Payments]), Web_Waterfall_Visits_by_Source[Campaign] = "Email" ) RETURN DIVIDE(Email_Pay,1000) |
| Web_Waterfall_Visits_by_Source | Portal | VAR Generic_Pay = CALCULATE(  SUM(Web_Waterfall_Visits_by_Source[Payments]), Web_Waterfall_Visits_by_Source[Campaign] = "Generic"  ) RETURN DIVIDE (Generic_Pay,1000) |
| Web_Waterfall_Visits_by_Source | Total | CALCULATE(DIVIDE(SUM(RPT_payment_detail[total_collections]),1000)) |
| Web_Waterfall_Visits_by_Source | SMS | VAR SMS_Pay = CALCULATE( SUM(Web_Waterfall_Visits_by_Source[Payments]), Web_Waterfall_Visits_by_Source[Campaign] = "SMS" ) RETURN DIVIDE(SMS_Pay,1000) |

---

## Users

_Add users here._

---

## Point of Contact

analytics@radiusgs.com
