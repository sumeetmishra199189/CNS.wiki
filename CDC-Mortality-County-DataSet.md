
# By Sumeet Mishra
## Summary

|Variable|	Value|
|----|-------|
|Data Set Characteristics|	Multivariate|
|Number of Instance|56448|
|Area|	USA|
|Attribute Characteristics|	Categorical,Integer|
|Number of Attributes|	7|
|Missing Values?|No	|
|Year range|	1999-2016|

## Overview

The data present drug poisoning deaths at the national, state, and county levels. The methods used to generate these county-level estimates differ from previously published methods . Briefly, the updated estimates were generated from Hierarchical Bayesian models with spatial and temporal random effects. With this updated methodology, point estimates are provided along with estimates of uncertainty (95% Credible Intervals), in contrast to prior releases that provided only estimated ranges of rates (e.g., 20-22 deaths per 100,000). Because these Hierarchical Bayesian models were more computationally intensive than the prior models, models including additional years (e.g., 1999-2002) or age-specific terms to compute age-adjusted values were not able to be implemented. Therefore, these updated county-level estimates represent crude death rates from 2003-2017, while the previously published estimates were estimated age-adjusted death rates from 1999-2016. These updated estimates may better capture higher drug overdose death rates in counties with small population sizes or small numbers of deaths.


## Source

We got the dataset from CDC data visualisation website for drug poisoning mortality county wise.
The name of the dataset is 'NCHS_-_Drug_Poisoning_Mortality_by_County__United_States'.
Below is the url for the page.  
https://www.cdc.gov/nchs/data-visualization/drug-poisoning-mortality/

## DataSet Information

|Columns|	Meaning|
|----------|----------------|
|FIPS      | FIPS represent different value for different County|
|Year      | Year data information|
|State     | State Name|
|FIPS State| FIPS State  represent different value for each State|
|County    | County Name|
|Population| Population in the County|
|Estimated_Age_Adjusted_Death_Rate| Age adjusted death rates per county|

## Attribute Information
<!--
### Datatypes
|Column Names|Datatypes|
|---|---|
|FIPS|                                                             int64|
|Year|                                                             int64|
|State|                                                           object|
|FIPS State    |                                                   int64|
|County      |                                                    object|
|Population    |                                                  object|
|Estimated Age-adjusted Death Rate, 16 Categories (in ranges) |   object|
-->
### Data Dictionary
|Column Names|Values|
|--|--|
|FIPS|1001,  1003,  1005, ..., 56041, 56043, 56045|
|Year|1999, 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009,2010, 2011, 2012, 2013, 2014, 2015, 2016|
|State|'Alabama', 'Alaska', 'Iowa', 'Arizona', 'Arkansas', 'California','Colorado', 'Connecticut', 'Delaware', 'District of Columbia','Florida', 'Georgia', 'Kansas', 'Hawaii', 'Idaho', 'Illinois','Texas', 'Indiana', 'Kentucky', 'Louisiana', 'Maine', 'Maryland','Massachusetts', 'Michigan', 'Minnesota', 'Mississippi','Missouri', 'Montana', 'Nebraska', 'Nevada', 'New Hampshire','New Jersey', 'New Mexico', 'New York', 'North Carolina','North Dakota', 'Ohio', 'Oklahoma', 'Oregon', 'Pennsylvania','Rhode Island', 'South Carolina', 'South Dakota', 'Tennessee','Utah', 'Vermont', 'Virginia', 'Washington', 'West Virginia','Wisconsin', 'Wyoming'|
|FIPS State|1,  2, 19,  4,  5,  6,  8,  9, 10, 11, 12, 13, 20, 15, 16, 17, 48,18, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36,37, 38, 39, 40, 41, 42, 44, 45, 46, 47, 49, 50, 51, 53, 54, 55, 56|
|County|'Autauga County, AL', 'Baldwin County, AL', 'Barbour County, AL',..., 'Uinta County, WY', 'WashakieCounty, WY','Weston County, WY'|
|Population|'42,963', '44,021', '44,889', ..., '6,594', '7,266', '7,234'|
|Estimated Age-adjusted Death Rate, 16 Categories (in ranges)|'2-3.9', '4-5.9', '6-7.9', '8-9.9', '10-11.9', '12-13.9','14-15.9', '16-17.9', '18-19.9', '20-21.9', '<2', '22-23.9', '24-25.9', '26-27.9', '28-29.9', '30+'|

### Data Description
||Population|
|--|--|
|count|       56448.0|
|mean|        96332.0|
|std|        310895.0|
|min|            55.0|

|50%|         25436.0|

|max      |10170292.0|



## Relevant Papers
Haffajee, R., Lin, L. A., Bohnert, A. S. B., & Goldstick, J. E. (2019). 3142 U.S. Counties with High Opioid-Overdose Mortality and Low Capacity to Deliver Medications for Opioid Use Disorder: an Observational Study. Journal of Clinical and Translational Science, 3(s1), 129–129[https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2736933]
## Papers That Cite This Data Set