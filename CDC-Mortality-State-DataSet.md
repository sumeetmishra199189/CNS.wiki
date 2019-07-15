# By Sumeet Mishra
## Summary

|Variable|	Value|
|----|-------|
|Data Set Characteristics|	Multivariate|
|Number of Instance|3021|
|Area|	USA|
|Attribute Characteristics|	Categorical,Integer,Float|
|Number of Attributes|	19|
|Missing Values?|1824/3021	|
|Year range|	1999-2017|

## Overview

The data present drug poisoning deaths at the state levels. The data has values from 1999-2017.  


## Source

We got the dataset from CDC data visualisation website for drug poisoning mortality county wise. The name of the dataset is 'NCHS_-_Drug_Poisoning_Mortality_by_State__United_States'. Below is the url for the page.
https://www.cdc.gov/nchs/data-visualization/drug-poisoning-mortality/

## DataSet Information

|Column Names| Meaning|
|---|---|
|State   |                                         State Name|
|Year |                                             Year data|
|Sex    |                                          Sexual orientation of person|
|Age Group  |                                      Age of the Group|
|Race and Hispanic Origin |                        Race|
|Deaths    |                                        No. of deaths|
|Population  |                                      Population of the  State|
|Crude Death Rate|                                The crude death rate is the number of deaths occurring among the population of a given geographical area during a given year, per 1,000 mid-year total population of the given geographical area during the same year.|
|Standard Error for Crude Rate |                  SE for CR|
|Low Confidence Limit for Crude Rate|             LCL for CR|
|Upper Confidence Limit for Crude Rate |          UCL for CR|
|Age-adjusted Rate  |                             The age-adjusted rates are rates that would have existed if the population under study had the same age distribution as the "standard" population. Therefore, they are summary measures adjusted for differences in age distributions.|
|Standard Error Age-adjusted Rate |               SE for AAR|
|Lower Confidence Limit for Age-adjusted Rate |   LCL for AAR|
|Upper Confidence for Age-adjusted Rate  |        UCL for AAR|
|State Crude Rate in Range |                       SCR in range|
|US Crude Rate  |                                 US CR|
|US Age-adjusted Rate  |                          US AAR|
|Unit    |                                         unit|

## Attribute Information
<!--
### Datatypes
|Column Names| Datatypes|
|---|---|
|State   |                                         object|
|Year |                                             int64|
|Sex    |                                          object|
|Age Group  |                                      object|
|Race and Hispanic Origin |                        object|
|Deaths    |                                        int64|
|Population  |                                      int64|
|Crude Death Rate|                                float64|
|Standard Error for Crude Rate |                  float64|
|Low Confidence Limit for Crude Rate|             float64|
|Upper Confidence Limit for Crude Rate |          float64|
|Age-adjusted Rate  |                             float64|
|Standard Error Age-adjusted Rate |               float64|
|Lower Confidence Limit for Age-adjusted Rate |   float64|
|Upper Confidence for Age-adjusted Rate  |        float64|
|State Crude Rate in Range |                       object|
|US Crude Rate  |                                 float64|
|US Age-adjusted Rate  |                          float64|
|Unit    |                                         object|
-->
### Data Dictionary
|Column Names|Values|
|---|---|
|State   | 'Alabama', 'Alaska', 'Arizona', 'Arkansas', 'California','Colorado', 'Connecticut', 'Delaware', 'District of Columbia','Florida', 'Georgia', 'Hawaii', 'Idaho', 'Illinois', 'Indiana','Iowa', 'Kansas', 'Kentucky', 'Louisiana', 'Maine', 'Maryland','Massachusetts', 'Michigan', 'Minnesota', 'Mississippi','Missouri', 'Montana', 'Nebraska', 'Nevada', 'New Hampshire','New Jersey', 'New Mexico', 'New York', 'North Carolina','North Dakota', 'Ohio', 'Oklahoma', 'Oregon', 'Pennsylvania','Rhode Island', 'South Carolina', 'South Dakota', 'Tennessee','Texas', 'United States', 'Utah', 'Vermont', 'Virginia','Washington', 'West Virginia', 'Wisconsin', 'Wyoming'                                 |
|Year |1999, 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009,2010, 2011, 2012, 2013, 2014, 2015, 2016, 2017                                  |
|Sex    |     'Both Sexes', 'Female', 'Male'                                    |
|Age Group  |       'All Ages', '0–14', '15–24', '25–34', '35–44', '45–54', '55–64','65–74', '75+' |                        
|Race and Hispanic Origin |  'All Races-All Origins', 'Hispanic', 'Non-Hispanic Black','Non-Hispanic White'                   |
|Deaths    | 169,  197,  216, ...,  853, 1074, 1177                                       |
|Population  | 4430143, 4447100, 4467634, ...,  586107,  585501,  579315                                    |
|Crude Death Rate|  3.8148,  4.4299,  4.8348, ..., 16.3793, 16.9086, 11.9106                             |
|Standard Error for Crude Rate |   0.29344, 0.31561, 0.32896, ..., 1.6717 , 1.69938, 1.43387              |
|Low Confidence Limit for Crude Rate|  3.2396,  3.8112,  4.19  , ..., 13.2673, 13.7425,  9.2672          |
|Upper Confidence Limit for Crude Rate |  4.3899,  5.0485,  5.4795, ..., 20.0019, 20.5856, 15.0737        |
|Age-adjusted Rate  |   3.8521,  4.4857,  4.8915, ..., 16.4454, 17.5871, 12.204                          |
|Standard Error Age-adjusted Rate | 0.29657, 0.31985, 0.33329, ..., 1.7294 , 1.81892, 1.51336              |
|Lower Confidence Limit for Age-adjusted Rate | 3.2708,  3.8588,  4.2382, ..., 13.2241, 14.195 ,  9.4188  |
|Upper Confidence for Age-adjusted Rate  | 4.4334,  5.1126,  5.5447, ..., 20.2142, 21.5453, 15.555      |
|State Crude Rate in Range |  '1.8–7.2', '7.2–10.5', '10.5–12.8', '12.8–16.7', '16.7–57.8', nan,'5.4–5.6', '4.5–5.2', '5.8–5.9', '6.1–6.7', '6.7–10.6', '7.3–7.6','8–8.3', '8.3–8.7', '9.3–10.5', '10.8–20.6', '6.2–7.4', '9.2–11.8','13.6–15', '15.7–17.6', '19–27.5', '3.9–4.6', '5.8–7.3', '8.2–9.1','9.6–10.6', '11.1–14.4', '2–2.2', '2.7–3', '3.1–3.5', '3.6–4.1','4.1–5.1', '4–4.4', '5.1–5.6', '5.8–6.2', '6.2–6.5', '7.3–11.7','4.3–5.3', '6.8–8.8', '10–11.6', '12.5–13.8', '14.6–19.1', '8.2–9','10.6–12.8', '14.8–14.9', '15–17', '18.3–29.1', '8.6–9.2','6.7–7.5', '7.6–8.2', '8.3–8.5', '9.3–15.9', '11.2–11.5','10.5–11.1', '11.6–11.7', '13–14.2', '15.7–30.8', '8–9.6','11.6–14.7', '17.2–18.3', '19–21.4', '23.2–35.8'                     |
|US Crude Rate  |  6.0382,  6.1882,  6.8057,  8.1766,  8.8881,  9.366 , 10.0884,11.5373, 11.9543, 11.9864, 12.0624, 12.4144, 13.2674, 13.2208,13.9127, 14.7574, 16.304 , 19.6925, 21.5637                               |
|US Age-adjusted Rate  |  6.057 ,  6.1749,  6.7922,  8.1957,  8.8765,  9.3831, 10.0699,11.4883, 11.8775, 11.8947, 11.9388, 12.2966, 13.1852, 13.1422,13.8005, 14.6831, 16.2923, 19.7851, 21.7048                       |
|Unit    |  'per 100,000 population'|
### Data Description

||	Deaths|	Population|	Crude Death Rate|	Standard Error for Crude Rate|	Low Confidence Limit for Crude Rate|	Upper Confidence Limit for Crude Rate|	Age-adjusted Rate|	Standard Error Age-adjusted Rate|	Lower Confidence Limit for Age-adjusted Rate|	Upper Confidence for Age-adjusted Rate|	US Crude Rate	|US Age-adjusted Rate|
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|count|3021.0	|3.021000e+03	|3021.0	|3021.0	|3021.0	|3021.0	|1197.0	|1197.0	|1197.0	|1197.0	|3021.0	|3021.0|
|mean	|2069.790798	|1.671394e+07	|11.189616	|0.442526	|10.339516	|12.094171	|12.332792	|0.563301	|11.245191	|13.471448	|12.011816	|11.980968|
|std|	5119.632635|	3.470463e+07|	9.378648|	0.335724|	9.113974|	9.646142|	6.796757|	0.410303|	6.482896|	7.161729|	4.073087|	4.091182|
|min|	1.000000|	2.381630e+05|	0.038900|	0.014280|	0.008000|	0.095100|	1.820500|	0.046710|	0.940700|	2.210100|	6.038200|	6.057000|
|50%|	508.000000|	6.483001e+06|	9.359800|	0.366330|	8.448500|	10.289600|	11.306000|	0.478240|	10.204100|	12.347600|	11.986400|	11.894700|
|max|	70237.000000|	3.257192e+08|	75.545700|	2.537110|	74.052200|	77.039200|	57.766200|	2.552740|	54.039700|	61.492700|	21.563700|	21.704800|

## Papers That Cite This Data Set

Haffajee, R., Lin, L. A., Bohnert, A. S. B., & Goldstick, J. E. (2019). 3142 U.S. Counties with High Opioid-Overdose Mortality and Low Capacity to Deliver Medications for Opioid Use Disorder: an Observational Study. Journal of Clinical and Translational Science, 3(s1), 129–129[https://doi.org/10.1017/cts.2019.293]