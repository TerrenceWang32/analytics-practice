# Module 3 decision log

| # | Stage | Decision | Why | Impact |
|---|---|---|---|---|
| 1 | cleaning accounts table | remove 25 records with duplicated account id | keepinng one record for only once to ensure the record accurarcy | rows: 2548 -> 2523 |
| 2 | cleaning accounts table | removing 3 test accounts | not actual accounts to use for analysis | rows: 2523 -> 2520 |
| 3 | cleaning accounts table | standardising categorical data - plan and contract type | avoid grouping accounts of the same nature in different groups | Plan: Basic, Enterprise, Pro; Contract type: Monthly, Annual |
| 4 | cleaning accounts table | converting the data type mrr to a numeric type, float is selected as it represents an amount of money | for later calculation | float format |
| 5 | cleaning accounts table | adding a helper column called tenure_months | to understand how long the accounts have been with the company | adding column tenure_months | 
| 6 | cleaning accounts table | filling the missing data for seats with median based on different types of plan | better for analysis with the 83 records than missing them | filling missing data with median based on each plan group |
| 7 | cleaning cancellations table | parsing the cancel_date column to date time data type | to filter accounts for the defined time snapshot | datetime format | 
| 8 | cleaning cancellations table | removing any accounts that were cancelled before or on 30 Jun 2026 (120 being removed), also removed them from accounts table | our of the scope for this analysis | rows: 529 -> 409, accounts: 2520 -> 2400 |
| 9 | joining accounts and cancellations table | adding a helper column - churned | to understand which accounts have already decided to cancel their accounts between Jul and Sep 2026 | col: churned added |
| 10 | cleaning usage_monthly table | building towards login changes between the first and second quarter of 2026 | for comparison analysis | usage_features table with 2400 rows |
| 11 | cleaning tickets table | parsing created_time to datetime format | for the ease of filtering time | created_time : datetime format |
| 12 | cleaning tickets table | standarising priority column | eliminate unnecessary confusion | keeping only: Low, Medium, High, Urgent |
| 13 | cleaning tickets table | creating the ticket feature table | to better understand the number of tickets each account has and how many of them are urgent | table: ticket_features |
| 14 | joining the feature tables | joining accounts_cancellations and usage_features and ticket_features | final table for the model | model_table |
| 15 | cleaning model_table | drop all the columns not in use for the final analysis | keep only the useful ones for the analysis for the final model | 2400, 15 |