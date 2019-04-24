![Robi Datathon 2019](https://axiata.com/datathon/bd/img/fbshare.png)
# Robi Axiata Datathon 2019 Problem Set Solution
Organised by Robi Axiata Ltd. and supported by Axiata Analytics, Datathon Bangladesh 2019 was Bangladesh’s first and biggest datathon revolving around the role of Big Data and Machine Learning in solving business problems.

Through this contest, the organiser provided 3 sets of problems on the real dataset which was properly anonymised, randomised and masked so that none can retrieve any private or sensitive information from this dataset.

## Problem 01: Find the Top 5 User by Total Revenue
### Strategy
First, we need to go through to the Data Description and understand the relationship between different fields and tables and how to get the desired data from SQL.
### Data Description

week_22_35_revenue_sample_1.csv

| Fields  | Explanation |
| ------------- | ------------- |
| msisdn  | Phone Number  |
| week_number  | Content Cell  |
| revenue_usd  | Content Cell  |

### ETL vs ELT
![ELT vs ETL](https://slideplayer.com/slide/12441042/74/images/6/ETL+vs+ELT+When+to+use+ELT+When+to+use+ETL.jpg)
### ER Diagram
This is the ER Diagram between the two relevant tables to understand the relationship and brainstorm the probable SQL command to get the desired data.
### SQL Command
```SQL
SELECT msisdn as user, SUM (revenue_usd) as total 
FROM revenue 
GROUP BY msisdn 
ORDER BY revenue_usd DESC 
LIMIT 5
```