# CDC Mortality County DataSet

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

### Data Description
||FIPS|	Year|	FIPS State|	Population|
|--|---|---|---|---|
|count|	56448.000000|	56448.000000|	56448.000000|	5.644800e+04|
|mean|	30430.185587|	2007.500000|	30.326531|	9.633207e+04|
|std|	15136.822130|	5.188173|	15.118709|	3.108950e+05|
|min|	1001.000000|	1999.000000|	1.000000|	5.500000e+01|
|25%|	19002.500000|	2003.000000|	19.000000|	1.109175e+04|
|50%|	29182.000000|	2007.500000|	29.000000|	2.543550e+04|
|75%|	45083.500000|	2012.000000|	45.000000|	6.508900e+04|
|max|	56045.000000|	2016.000000|	56.000000|	1.017029e+07|

### Unique Values
|Column Names|Unique Values|
|--|--|
|FIPS|1001,  1003,  1005, ..., 56041, 56043, 56045|
|Year|1999, 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009,2010, 2011, 2012, 2013, 2014, 2015, 2016|
|State|'Alabama', 'Alaska', 'Iowa', 'Arizona', 'Arkansas', 'California','Colorado', 'Connecticut', 'Delaware', 'District of Columbia','Florida', 'Georgia', 'Kansas', 'Hawaii', 'Idaho', 'Illinois','Texas', 'Indiana', 'Kentucky', 'Louisiana', 'Maine', 'Maryland','Massachusetts', 'Michigan', 'Minnesota', 'Mississippi','Missouri', 'Montana', 'Nebraska', 'Nevada', 'New Hampshire','New Jersey', 'New Mexico', 'New York', 'North Carolina','North Dakota', 'Ohio', 'Oklahoma', 'Oregon', 'Pennsylvania','Rhode Island', 'South Carolina', 'South Dakota', 'Tennessee','Utah', 'Vermont', 'Virginia', 'Washington', 'West Virginia','Wisconsin', 'Wyoming'|
|FIPS State|1,  2, 19,  4,  5,  6,  8,  9, 10, 11, 12, 13, 20, 15, 16, 17, 48,18, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36,37, 38, 39, 40, 41, 42, 44, 45, 46, 47, 49, 50, 51, 53, 54, 55, 56|
|County|'Autauga County, AL', 'Baldwin County, AL', 'Barbour County, AL',..., 'Uinta County, WY', 'WashakieCounty, WY','Weston County, WY'|
|Population|'42,963', '44,021', '44,889', ..., '6,594', '7,266', '7,234'|
|Estimated Age-adjusted Death Rate, 16 Categories (in ranges)|'2-3.9', '4-5.9', '6-7.9', '8-9.9', '10-11.9', '12-13.9','14-15.9', '16-17.9', '18-19.9', '20-21.9', '<2', '22-23.9', '24-25.9', '26-27.9', '28-29.9', '30+'|

## Relevant Papers

## Papers That Cite This Data Set