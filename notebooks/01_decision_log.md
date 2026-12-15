# Module 1 decision log

| # | Stage | Decision | Why | Impact |
|---|---|---|---|---|
| 1 | Cleaning orders df | Dropped exact duplicate rows | Jun migration recorded 420 orders twice | 60,224 -> 59,804 rows |
| 2 | Cleaning orders df | Kept returns as negative totals | Brief asks for revenue of net of returns | - |
| 3 | Cleaning orders df | Dropped TEST customers | 5 TEST customer records did not represent real orders | 59,804 -> 59,799 rows |
| 4 | Cleaning orders df | Standardised values in column channel | All variants are the representation of these two values | Online and In-store |
| 5 | Cleaning orders df | Converted total order amount to numeric value | To calcuate revenue and compare differences among quarters | float number |
| 6 | Cleaning orders df | Converted order date to date format from string | To extract quarter information from date | Datetime data format | 
| 7 | Cleaning orders df | Adding quarter column | To easily group data of the same quarter for future comparsion and analysis | Quarter |
| 8 | Cleaning stores df | Standardised values in state column | All variants represent the three states and online platform | VIC, NSW, QLD, Online |
| 9 | Cleaning stores df | Converted store open date and close date to date format | For analysis of the cause on Q3 performance | Datetime date format |
| 10 | Cleaning | Left customers data frame untouched | It is not closely related to the analysis for this time | Kept isolated |
| 11 | Joining dfs | Left joining orders and stores | To bring in the information of stores, along with states for analysis | Joined df as output (csv) |