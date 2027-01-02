# Call the 300 accounts on the list: they're 2.5× more likely to cancel. The warning signs are monthly contracts, falling logins and repeated support tickets.

## Warning signs table
| Feature | Effect | Likely Range |
| --- | --- | --- |
| Monthly contract (vs annual) | Monthly accounts have about 3x the odds of churning vs annual, holding the rest steady | 2.5x - 4.7x |
| login_change, per +1.0 | Each 10% fall in logins: about about +19% odds | likely +14% to +24% |
| each extra ticket (90 days) | Each ticket raises the odds about 45% | 23% - 70% |
| tenure, per month | Each extra month lowers the odds by about 2%, per year about -22% | per year likely -13% to 30% |

No clear effect once these are included: plan, seat usage, account size, and login level. It's the drop in logins that matters, not a low level.

## Call list
The list includes 300 accounts in call_list.csv. The expected hit rate is 42% (between 40-45%) without action.

These 300 includes 34% of the at risk accounts. In other words, calling these 300 accounts, we are reaching 1 in 3 at-risk customers.

## Causes for churning
| reason | percentage | can act or not |
| --- | --- | --- |
| business closed | 20% | no |
| poor support | 18% | yes |
| missing features | 17% | yes |
| not using it | 15% | yes |
| too expensive | 15% | yes |
| move to competitor | 15% | yes | 

We would not be able to prevent a business closure (20%), while we can improve the rest, that is about 80%. In other words, 4 in 5 cancellations are for reasons we can influence.

## Suggested actions
1. Offering accounts with monthly subscription a discounted annual subscription plan
2. An automatic alert when logins fall 30% or more or when there are 3+ tickets in 90 days
3. Send the "missing features" and "too expensive" feedback to product and pricing teams

## Reliability and limits
A random split from only one snapshot (next step: test on an older snapshot). On accounts the model hadn't seen, the top quarter of its list churned at 42% vs 17% overall, a 2.5× lift.

## chart
![Churn Rate Trend by reduced number of logins](reduced_login.png)