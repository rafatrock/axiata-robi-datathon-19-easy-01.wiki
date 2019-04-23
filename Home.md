# Robi Axiata Datathon 2019 Problem Set Solution
## Find the Top 5 User by Total Revenue (Point 1)
### Strategy
First, we need to go through to the Data Description and understand the relationship between different fields and tables and how to get the desired data from SQL.
### SQL Command
```SQL
SELECT msisdn as user, SUM (revenue_usd) as total 
FROM revenue 
GROUP BY msisdn 
ORDER BY revenue_usd DESC 
LIMIT 5
```