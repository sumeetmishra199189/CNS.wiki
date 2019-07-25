# By Sumeet Mishra
## Summary

|Variable|	Value|
|----|-------|
|Data Set Characteristics|	Multivariate|
|Number of Instance|52|
|Area|	USA|
|Attribute Characteristics|	Categorical,Integer|
|Number of Attributes|	6|
|Missing Values?|No	|
|Year range|	2013(Kaiser Family Foundation estimates based on the Medicaid Statistical Information System (MSIS) data from FY 2013. Because 2013 data were unavailable, 2012 data were used for North Carolina, Kansas, and Rhode Island. 2011 data were used for Colorado.)|

## Overview

This is part of the dataset taken which provides information about the states health coverage programs for the low-income, including Medicaid and the Children's Health Insurance Program (CHIP). Includes topics such as enrollment, eligibility requirements, managed care participation, spending and federal matching amounts, and enrollment practices.


## Source

We got the dataset from Kaiser Family Foundation website for Medicaid Enrollment by Race/Ethnicity dataset.
The name of the dataset is 'medicaid_beneficiaria_raw_data.csv'.
Below are the urls for the page.  
 https://www.kff.org/medicaid/state-indicator/medicaid-enrollment-by-raceethnicity/?dataView=1&currentTimeframe=0&sortModel=%7B%22colId%22:%22Location%22,%22sort%22:%22asc%22%7D
 


## DataSet Information

|Columns|	Meaning|
|----------|----------------|
|Location|Location for the data, 1st row is the USA and the rest are State wise data|  
|White|white population|        
|Black|Black population|       
|Hispanic|Hispanic population|     
|Other   |Other population|     
|Total    |Total Population|

## Attribute Information
<!--
### Datatypes
|Column Names|Datatypes|
|---|---|
|Location|    object|
|White    |    int64|
|Black     |  object|
|Hispanic  |   int64|
|Other     |   int64|
|Total     |   int64|
-->
### Data Dictionary
|Column Names|Values|
|--|--|
|Location|   'United States', 'Alabama', 'Alaska', 'Arizona', 'Arkansas','California', 'Colorado', 'Connecticut', 'Delaware','District of Columbia', 'Florida', 'Georgia', 'Hawaii', 'Idaho','Illinois', 'Indiana', 'Iowa', 'Kansas', 'Kentucky', 'Louisiana','Maine', 'Maryland', 'Massachusetts', 'Michigan', 'Minnesota','Mississippi', 'Missouri', 'Montana', 'Nebraska', 'Nevada','New Hampshire', 'New Jersey', 'New Mexico', 'New York','North Carolina', 'North Dakota', 'Ohio', 'Oklahoma', 'Oregon','Pennsylvania', 'Rhode Island', 'South Carolina', 'South Dakota','Tennessee', 'Texas', 'Utah', 'Vermont', 'Virginia', 'Washington','West Virginia', 'Wisconsin', 'Wyoming' |
|White    | 29253700,   512300,    51300,   586100,   402000,  2352400,253600,   413500,   111300,     5100,  1467600,   798900,80000,   287300,  1165800,   854700,   306700,   258300,729800,   499200,   297100,   366900,   505800,  1322500,664400,   279800,   737200,   107400,   157800,   151400,152400,   514400,   297600,  1931100,   850800,    53800,1815600,   530900,   482100,  1444700,    66300,   449700,75200,   947700,  1071800,   340000,   147100,   465400,699800,   407800,   716100,    67200  |
|Black     | 15517400,   495800,     8100,   119700,   187500,  1041600,50800,   165700,   100600,   212300,  1155100,   923200,3700,    NSD,   881900,   269000,    40200,    58500,116900,   695000,    10900,   567300,   130700,   670500,212900,   448500,   277500,     1300,    36300,    76400,4100,   349000,    12800,  1305200,   742400, 4500,783100,   122900,    30400,   643800,    14000,   507400, 4600,   454800,   832500,     3500,   422500,    83900, 22100,   205500,     2200 |
|Hispanic  | 17748800,    57900,     4900,   676300,    59000,  6815400,246900,   242100,    40600,    20100,  1237100,     9300,2000,      100,   707700,   125700,    38800,    82700,30000,    45200,   118600,   230600,   130200,    92000,18300,    55600,     4600,    45400,   145900,     9400,220300,   229800,  1723400,   221100,     3600,    91200,153400,   157800,   323200,    31400,    60900,     5700,84900,  2617500,    17500,      900,   126300,   242500,127800,    12300 |
|Other     |  9812600,   49400,   75400,  285600,   70400, 2013300,  193800,25400,    6600,   11600,  453600,  261500,  219100,    5500,311600,   40200,  259100,   30800,   70300,   92300,   61600,124500,  705900,  178700,  186000,   39900,   60600,   32300, 37200,   45100,  159700,  130200, 1092400,  170400,   23400,34700,  180500,   90900,  157900,   84300,   74400,   51800,80600,  685200,   20200,   55800,  129200,  395000,    6500,229200,    7700|
|Total     | 72332500,  1115400,   139800,  1667700,   718900, 12222700,745100,   846700,   259100,   249100,  4313500,  1992900,304900,   292800,  3067000,  1289600,   644800,   430400,947000,  1331700,   374400,  1177300,  1572900,  2301900,1155400,   786500,  1130900,   145600,   276600,   418800,171500,  1243300,   670400,  6052000,  1984800,    85300,2724500,   987700,   761200,  2569600,   195900,  1092400,137300,  1567900,  5207100,   385700,   207400,  1143500,1421100,   436500,  1278500,    89300 |

### Data Description
||White|	Black|	Hispanic|	Other|	Total|
|--|--|--|--|--|--|
|count|	52.00|	52.00|	52.00|	52.00|	52.00|
|mean|	1125142.31|	596819.23|	682648.08|	377411.54|	2782015.38|
|std|	4010480.08|	2138339.14|	2620572.27|	1373527.90|	10028531.54|
|min|	5100.00|	0.00|	100.00|	5500.00|	85300.00|
|50%|	457550.00|	148200.00|	83800.00|	82450.00|	967350.00|
|max|	29253700.00|	15517400.00|	17748800.00|	9812600.00|	72332500.00|



## Papers That Cite This Data Set
