# By Sumeet Mishra
## Summary

|Variable|	Value|
|----|-------|
|Data Set Characteristics|	Multivariate|
|Number of Instance|47040|
|Area|	USA|
|Attribute Characteristics|	Categorical,Integer,Float|
|Number of Attributes|	12|
|Missing Values?|No	|
|Year range|	2003-2017|

## Overview

These data present drug poisoning deaths at county levels. The methods used to generate these county-level estimates differ from previously published methods. Briefly, the updated estimates were generated from Hierarchical Bayesian models with spatial and temporal random effects. With this updated methodology, point estimates are provided along with estimates of uncertainty (95% Credible Intervals), in contrast to prior releases that provided only estimated ranges of rates (e.g., 20-22 deaths per 100,000). Because these Hierarchical Bayesian models were more computationally intensive than the prior models, models including additional years (e.g., 1999-2002) or age-specific terms to compute age-adjusted values were not able to be implemented. Therefore, these updated county-level estimates represent crude death rates from 2003-2017, while the previously published estimates were estimated age-adjusted death rates from 1999-2016. These updated estimates may better capture higher drug overdose death rates in counties with small population sizes or small numbers of deaths.

## Source

We got the dataset from CDC data visualisation website for drug poisoning mortality county wise.
The name of the dataset is 'NCHS_-_Drug_Poisoning_Mortality_by_County__United_States'.
Below are the urls for the page.  
1. https://www.cdc.gov/nchs/data-visualization/drug-poisoning-mortality/
 
2. https://opioid.amfar.org/about/sources

## DataSet Information

|Columns|	Meaning|
|----------|----------------|
|FIPS      | FIPS represent different value for different County|
|Year      | Year data information|
|State     | State Name|
|FIPS State| FIPS State  represent different value for each State|
|County    | County Name|
|Population| Population in the County|
|Model-based Death Rate| Model based death rates per county|
|Standard Deviation|        SD of Model-based Death Rate|
|Lower Confidence Limit|    LCL of Model-based Death Rate|
|Upper Confidence Limit|    UCL of Model-based Death Rate|
|Urban/Rural Category|      Urban or Rural category|
|Census Division|           Division on census|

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
|Model-based Death Rate|    float64|
|Standard Deviation      |  float64|
|Lower Confidence Limit |   float64|
|Upper Confidence Limit|    float64|
|Urban/Rural Category |      object|
|Census Division     |        int64|
-->
### Data Dictionary
|Column Names|Values|
|--|--|
|FIPS|1001,  1003,  1005, ..., 56041, 56043, 56045|
|Year|2003, 2004, 2005, 2006, 2007, 2008, 2009, 2010, 2011, 2012, 2013,2014, 2015, 2016, 2017|
|State|'Alabama', 'Alaska', 'Iowa', 'Arizona', 'Arkansas', 'California','Colorado', 'Connecticut', 'Delaware', 'District of Columbia','Florida', 'Georgia', 'Kansas', 'Hawaii', 'Idaho', 'Illinois','Texas', 'Indiana', 'Kentucky', 'Louisiana', 'Maine', 'Maryland','Massachusetts', 'Michigan', 'Minnesota', 'Mississippi','Missouri', 'Montana', 'Nebraska', 'Nevada', 'New Hampshire','New Jersey', 'New Mexico', 'New York', 'North Carolina','North Dakota', 'Ohio', 'Oklahoma', 'Oregon', 'Pennsylvania','Rhode Island', 'South Carolina', 'South Dakota', 'Tennessee','Utah', 'Vermont', 'Virginia', 'Washington', 'West Virginia','Wisconsin', 'Wyoming'|
|FIPS State|1,  2,  4,  5,  6,  8,  9, 10, 11, 12, 13, 15, 16, 17, 18, 19, 20,21, 22, 23, 24, 25, 26, 27, 28,29, 30, 31, 32, 33, 34, 35, 36, 37,38, 39, 40, 41, 42, 47, 44, 45, 46, 48, 49, 50, 51, 55, 53, 54, 56|
|County|'Autauga County, AL', 'Baldwin County, AL', 'Barbour County, AL',..., 'Uinta County, WY', 'WashakieCounty, WY','Weston County, WY'|
|Population|46800, 48366, 49676, ...,  6646,  6594,  7136|
|Model-based Death Rate|6.75227048,  6.94864523,  6.58798881,...,14.9030804 ,17.22874762, 18.5512652|
|Standard Deviation      |1.53237159, 1.44918927, 1.37659523, ..., 3.46345909, 4.00558484,4.31308953|
|Lower Confidence Limit |4.39490671,  4.64430229,  4.39989498, ...,  9.61360577,11.11283412, 11.96617452 |
|Upper Confidence Limit|  10.37079718, 10.30284059,  9.77489034, ..., 23.11802556,26.7310668 , 28.78342323|
|Urban/Rural Category|'Medium Metro', 'Micropolitan','Noncore','Small Metro','Large Central Metro','Large Fringe Metro'|
|Census Division     |   6, 9, 8, 7, 1, 5, 3, 4, 2 |

### Data Description
||Population|Model-based Death Rate|
|--|--|--|
|count|       47040.0|47040.0|
|mean|        98391.0|14.0|
|std|        316425.0|6.0|
|min |           55.0|2.0|
|50%  |       25595.0|12.0|
|max   |   10163507.0|130.0|



## Papers That Cite This Data Set
Haffajee, R., Lin, L. A., Bohnert, A. S. B., & Goldstick, J. E. (2019). 3142 U.S. Counties with High Opioid-Overdose Mortality and Low Capacity to Deliver Medications for Opioid Use Disorder: an Observational Study. Journal of Clinical and Translational Science, 3(s1), 129–129[https://doi.org/10.1017/cts.2019.293]