# Amex Neustar

---

## Description

_Add report description here._

---

## Pages

### Summary
![Summary](Git%20Integration%20Test_Amex%20Neustar_page1.png)

_Add page description here._

### Intensity, RPCs and WPCs
![Intensity, RPCs and WPCs](Git%20Integration%20Test_Amex%20Neustar_page2.png)

_Add page description here._

### Scored Phones and Call Attempts
![Scored Phones and Call Attempts](Git%20Integration%20Test_Amex%20Neustar_page3.png)

_Add page description here._

### Detail - Amex Portfolios
![Detail - Amex Portfolios](Git%20Integration%20Test_Amex%20Neustar_page4.png)

_Add page description here._

### Active Account Phone Inventory
![Active Account Phone Inventory](Git%20Integration%20Test_Amex%20Neustar_page5.png)

_Add page description here._

### Definitions
![Definitions](Git%20Integration%20Test_Amex%20Neustar_page6.png)

_Add page description here._

---

---

## Sources

| TableName                                              | Source Type              | Database         | Schema | Table                                                  |
| ------------------------------------------------------ | ------------------------ | ---------------- | ------ | ------------------------------------------------------ |
| Abbreviations                                          | Hardcoded Embedded Table |                  |        |                                                        |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | SQL                      | CLIENT_ANALYTICS | dbo    | Amex_Neustar_Active_Account_Phone_Inventory_Summarized |
| Contactability-TimeZone-Category                       | Hardcoded Embedded Table |                  |        |                                                        |
| Definitions                                            | Hardcoded Embedded Table |                  |        |                                                        |

---

## DAX Tables

| TableName                                              | Expression                                                                                                                                                                                             |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| DateTableTemplate_e605ec90-3770-48c2-9e4d-510e2a16d20a | Calendar(Date(2015,1,1), Date(2015,1,1))                                                                                                                                                               |
| LocalDateTable_5aa501fa-0b68-4c46-954c-1ec018c41968    | Calendar(Date(Year(MIN('Neustar Summarized data'[Insert Date])), 1, 1), Date(Year(MAX('Neustar Summarized data'[Insert Date])), 12, 31))                                                               |
| LocalDateTable_d57edeff-bbc0-4950-ad16-c74095fda163    | Calendar(Date(Year(MIN('Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Insert Date])), 1, 1), Date(Year(MAX('Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Insert Date])), 12, 31)) |

---

## Schema

| TableName                                              | Column                      | DataType |
| ------------------------------------------------------ | --------------------------- | -------- |
| Abbreviations                                          | Field                       | string   |
| Abbreviations                                          | Meaning                     | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | PhoneActivity               | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | PhoneType                   | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Contactability              | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Neustar_Result              | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | PortFolios                  | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Balance                     | decimal  |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Phones                      | int64    |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Balance Range               | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Date Range                  | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Insert Date                 | dateTime |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Sort Order of Neustar Score | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Sort Order of PhoneActivity | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | TimeZone                    | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Category                    | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Segment                     | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | ClientId                    | string   |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Frequency                   | string   |
| Contactability-TimeZone-Category                       | TimeZone                    | string   |
| Contactability-TimeZone-Category                       | Category                    | string   |
| Contactability-TimeZone-Category                       | Contactability Score        | string   |
| Definitions                                            | Field                       | string   |
| Definitions                                            | Formula                     | string   |
| Neustar Summarized data                                | PhoneType                   | string   |
| Neustar Summarized data                                | Cnt_Attempt                 | int64    |
| Neustar Summarized data                                | Score_phone                 | int64    |
| Neustar Summarized data                                | total_RPC                   | int64    |
| Neustar Summarized data                                | total_WPC                   | int64    |
| Neustar Summarized data                                | Unq_RPC                     | int64    |
| Neustar Summarized data                                | Unq_WPC                     | int64    |
| Neustar Summarized data                                | neustar_score               | string   |
| Neustar Summarized data                                | Portfolios                  | string   |
| Neustar Summarized data                                | phoneactivity               | string   |
| Neustar Summarized data                                | Contactability              | string   |
| Neustar Summarized data                                | Balance                     | decimal  |
| Neustar Summarized data                                | Sort Order of Neustar Score | string   |
| Neustar Summarized data                                | Sort Order of phoneactivity | string   |
| Neustar Summarized data                                | neustar_score (groups)      |          |
| Neustar Summarized data                                | TimeZone                    | string   |
| Neustar Summarized data                                | Category                    | string   |
| Neustar Summarized data                                | Balance Range               | string   |
| Neustar Summarized data                                | Date Range                  | string   |
| Neustar Summarized data                                | Insert Date                 | dateTime |
| Neustar Summarized data                                | Segment                     | string   |
| Neustar Summarized data                                | ClientId                    | string   |
| Neustar Summarized data                                | Frequency                   | string   |

---

## Measures

| TableName                                              | Measure                                   | Expression                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------ | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Phone Inventory Selected Date Range       | SELECTEDVALUE(Amex_Neustar_Active_Account_Phone_Inventory_Summarized[Date Range], "All Date Ranges are selected.. Please select only one Date Range.")                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Phone Inventory Selected Segment          | IF( COUNTROWS(DISTINCT(ALL(Amex_Neustar_Active_Account_Phone_Inventory_Summarized[Segment]))) = COUNTROWS(DISTINCT(ALLSELECTED(Amex_Neustar_Active_Account_Phone_Inventory_Summarized[Segment]))) ,"All Segments(AXP Legal, Recover, RLK Series)",[Phone Inventory List of Segment values])<br>-----SELECTEDVALUE('Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment], "Multiple Segments are selected.. Please select only one Segment at a time")                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Phone Inventory List of Segment values    | VAR __DISTINCT_VALUES_COUNT = DISTINCTCOUNT('Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment])<br>VAR __MAX_VALUES_TO_SHOW = 5<br>RETURN<br>IF(<br>__DISTINCT_VALUES_COUNT > __MAX_VALUES_TO_SHOW,<br>CONCATENATE(<br>CONCATENATEX(<br>TOPN(<br>__MAX_VALUES_TO_SHOW,<br>VALUES('Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment]),<br>'Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment],<br>ASC<br>),<br>'Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment],<br>", ",<br>'Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment],<br>ASC<br>),<br>", etc."<br>),<br>CONCATENATEX(<br>VALUES('Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment]),<br>'Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment],<br>", ",<br>'Amex_Neustar_Active_Account_Phone_Inventory_Summarized'[Segment],<br>ASC<br>)<br>) |
| Amex_Neustar_Active_Account_Phone_Inventory_Summarized | Phone Inventory Selected Date Range Gauge | IF( [Phone Inventory Selected Date Range] = "All Date Ranges are selected.. Please select only one Date Range.",  "#F8696B", "#63BE7B")                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Neustar Summarized data                                | Intensity                                 | CALCULATE(DIVIDE(SUM('Neustar Summarized data'[Cnt_Attempt]), SUM('Neustar Summarized data'[Score_phone])))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Neustar Summarized data                                | RPC % per unique dialed                   | CALCULATE(DIVIDE(SUM('Neustar Summarized data'[Unq_RPC]), SUM('Neustar Summarized data'[Score_phone])))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Neustar Summarized data                                | WPC % per unique dialed                   | CALCULATE(DIVIDE(SUM('Neustar Summarized data'[Unq_WPC]), SUM('Neustar Summarized data'[Score_phone])))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Neustar Summarized data                                | RPC % per Attempt                         | CALCULATE(DIVIDE(SUM('Neustar Summarized data'[total_RPC]), SUM('Neustar Summarized data'[Cnt_Attempt])))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Neustar Summarized data                                | WPC % per Attempt                         | CALCULATE(DIVIDE(SUM('Neustar Summarized data'[total_WPC]), SUM('Neustar Summarized data'[Cnt_Attempt])))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Neustar Summarized data                                | Percentile for RPC % per unique dialed    | Calculate(PERCENTILEX.EXC('Neustar Summarized data',[RPC % per unique dialed],0.5)<br>----,ALL(Recovery[neustar_score])<br>)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Neustar Summarized data                                | Percentile for WPC % per Unique Dialed    | Calculate(PERCENTILEx.EXC('Neustar Summarized data',[WPC % per unique dialed],0.5))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Neustar Summarized data                                | 50th Percentile in RPC% per unique dialed | VAR temptable =  SUMMARIZE('Neustar Summarized data',[phoneactivity],[neustar_score],"RPCU",[RPC % per unique dialed])<br>RETURN<br>PERCENTILEX.EXC(temptable,[RPCU],0.25)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Neustar Summarized data                                | Cond Formatting RPC% per unique dialed    | VAR temptable =  SUMMARIZE('Neustar Summarized data',[phoneactivity],[neustar_score],"RPCU",[RPC % per unique dialed])<br>RETURN<br>---1st Quartile ---><br>IF([RPC % per unique dialed] <= VALUE(PERCENTILEX.INC(temptable,[RPCU],0.25)),1,<br>---2nd Quartile --><br>IF([RPC % per unique dialed] <= VALUE(PERCENTILEX.INC(temptable,[RPCU],0.5)),2,<br>---3rd Quartile --><br>IF([RPC % per unique dialed] <= VALUE(PERCENTILEX.INC(temptable,[RPCU],0.75)),3,<br>---4th Quartile --><br>IF([RPC % per unique dialed] > VALUE(PERCENTILEX.INC(temptable,[RPCU],0.75)),4))))                                                                                                                                                                                                                                                                                                                                  |
| Neustar Summarized data                                | Measure                                   | VAR temptable =  SUMMARIZE('Neustar Summarized data',[phoneactivity],[Neustar_score],"RPCU",[RPC % per unique dialed])<br>VAR temptable2 =  CALCULATE(PERCENTILEX.INC(SUMMARIZE('Neustar Summarized data',[phoneactivity],[Neustar_score],"RPCU",[RPC % per unique dialed]),[RPCU],0.5))<br>RETURN<br>---IF(CALCULATE([RPC % per unique dialed]) <  value(temptable2) , 1,0)<br>VALUE(temptable2)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Neustar Summarized data                                | 75th Percentile RPC %                     | CALCULATE(<br>PERCENTILEX.INC('Neustar Summarized data',[RPC % per unique dialed],0.5)<br>---,<br>---ALLSELECTED('Recovery'[neustar_score]),<br>---ALLSELECTED('Recovery'[Sort Order of Neustar Score])<br>---,<br>---ALL('Recovery'[neustar_score],<br>---'Recovery'[Sort Order of Neustar Score])<br>---,<br>---ALLSELECTED('Recovery'[neustar_score]),<br>---ALLSELECTED('Recovery'[Sort Order of Neustar Score])<br>---ALL(<br>---'Recovery'[phoneactivity],<br>---'Recovery'[Sort Order of phoneactivity])<br>)                                                                                                                                                                                                                                                                                                                                                                                            |
| Neustar Summarized data                                | Selected Date Range                       | SELECTEDVALUE('Neustar Summarized data'[Date Range], "All Date Ranges are selected.. Please select only one Date Range.")                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Neustar Summarized data                                | Selected Segment                          | IF( COUNTROWS(DISTINCT(ALL('Neustar Summarized data'[Segment]))) = COUNTROWS(DISTINCT(ALLSELECTED('Neustar Summarized data'[Segment]))) ,"All Segments(AXP Legal, Recover, RLK Series)",[List of Segment values])<br>--- SELECTEDVALUE('Neustar Summarized data'[Segment], "Multiple Segments are selected.. Please select only one Segment at a time")                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Neustar Summarized data                                | List of Segment values                    | VAR __DISTINCT_VALUES_COUNT = DISTINCTCOUNT('Neustar Summarized data'[Segment])<br>VAR __MAX_VALUES_TO_SHOW = 5<br>RETURN<br>IF(<br>__DISTINCT_VALUES_COUNT > __MAX_VALUES_TO_SHOW,<br>CONCATENATE(<br>CONCATENATEX(<br>TOPN(<br>__MAX_VALUES_TO_SHOW,<br>VALUES('Neustar Summarized data'[Segment]),<br>'Neustar Summarized data'[Segment],<br>ASC<br>),<br>'Neustar Summarized data'[Segment],<br>", ",<br>'Neustar Summarized data'[Segment],<br>ASC<br>),<br>", etc."<br>),<br>CONCATENATEX(<br>VALUES('Neustar Summarized data'[Segment]),<br>'Neustar Summarized data'[Segment],<br>", ",<br>'Neustar Summarized data'[Segment],<br>ASC<br>)<br>)                                                                                                                                                                                                                                                         |
| Neustar Summarized data                                | Selected Date Range Gauge                 | IF( [Selected Date Range] = "All Date Ranges are selected.. Please select only one Date Range.",  "#F8696B", "#63BE7B")                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

---

## Users

_Add users here._

---

## Point of Contact

analytics@radiusgs.com
