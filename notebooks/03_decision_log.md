# Module 3 decision log

| # | Stage | Decision | Why | Impact |
|---|---|---|---|---|
| 1 | cleaning accounts table | remove 25 records with duplicated account id | keepinng one record for only once to ensure the record accurarcy | rows: 2548 -> 2523 |
| 2 | cleaning accounts table | removing 3 test accounts | not actual accounts to use for analysis | rows: 2523 -> 2520 |
| 3 | cleaning accounts table | standardising categorical data - plan and contract type | avoid grouping accounts of the same nature in different groups | Plan: Basic, Enterprise, Pro; Contract type: Monthly, Annual |
| 4 | cleaning accounts table | converting the data type mrr to a numeric type, float is selected as it represents an amount of money | for later calculation | float format |
| 5 | cleaning accounts table | adding a helper column called tenure_months | to understand how long the accounts have been with the company | adding column tenure_months | 
| 6 | cleaning accounts table | filling the missing data for seats with median based on different types of plan | better for analysis with the 83 records than missing them | filling missing data with median based on each plan group |