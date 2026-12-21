# Module 2 decision log

| # | Stage | Decision | Why | Impact |
|---|---|---|---|---|
| 1 | cleaning sales df | convert price from string to float for future calculation of property sales price | cleaned column contains values of float data type |
| 2 | cleaning sales df | parse sale date to datetime data type for future use | new column contains date in date time format |
| 3 | cleaning sales df | drop columns, including both original and newly created helper columns that are not going to be used and rename the columns | cols number: 7 -> 5 | 
| 4 | cleaning sales df | drop non-market sales to obtain more accurate information for analysis, rule: any properties sold under $100000 | rows: 3000 -> 2991, all dropping rows are documented separately below |
| 5 | cleaning properties df | standardise the suburb names to be capitalised as how they are in suburbs dataset | all suburb names capitalised | 
| 6 | cleaning properties df | standardise the has_pool to only 2 values | 1 meaning having a pool at the property while 0 means none | 
| 7 | cleaning properties df | replace impossible data of both bedrooms (0 and 33) and building_sqm (-1.0 and 9999.0) with nan | 2 records for each updated | 
| 8 | building the final df | left join sales df with properties and then suburbs | a df with a shape of 2991-17 |
| 9 | building the final df | keep only data for houses, which is what the client wants | 2991 -> 1920
| 10 | building the final df | create 2 feature columns for analysis, age_at_sale and years_since_2023 | cols: 18 -> 20
| 11 | building the final df | drop nan values | row: 1920 -> 1918














| dropped rows at step 4 | 
	sale_id	property_id	sale_method	price	sale_date
15	S00016	P01435	Auction	56000.0	2023-01-08
312	S00313	P01507	Auction	10.0	2023-04-16
381	S00382	P01384	Private sale	100.0	2023-05-10
1167	S01168	P03554	Private sale	1.0	2024-02-18
1891	S01892	P01767	Auction	1.0	2024-11-10
2321	S02322	P00542	Private sale	67000.0	2025-04-23
2461	S02462	P03006	Auction	5000.0	2025-06-10
2602	S02603	P03843	Private sale	1.0	2025-08-08
2627	S02628	P01435	Auction	87000.0	2025-08-20
