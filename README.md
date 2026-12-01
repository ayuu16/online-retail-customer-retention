 
# Customer Retention and Win-back Analysis (Online Retail II)

Which customers drive sales, how fast do new customers stop buying, and which valuable customers are most at risk of going quiet?

## Dataset
Online Retail II (UCI Machine Learning Repository), UK online retailer transactions, 2009-2011. Spend is gross purchase value in GBP.

## What I did
1. Cohort retention: grouped customers by the month of their first purchase and tracked how many came back each month (heatmap).
2. RFM segmentation: scored customers on recency, frequency and monetary value and grouped them into Loyal, At risk, Lapsed and Recent/occasional.
3. Churn model: predicted which customers would make no purchase in Oct-Nov, using a time-based holdout (trained on earlier data, tested on later data) and compared it with a simple recency-only rule.
4. Win-back list: ranked high-value customers by model score.
5. Dashboard: built in Looker Studio (PDF export included in this repo).

## Key findings
- Loyal customers are 35% of customers but 75% of sales.
- The biggest drop in repeat buying happens in the month right after a customer's first purchase.
- Among high-value customers (top 25% by past spend), 24.9% made no purchase in Oct-Nov. In the 150 highest-scored high-value customers, 52.7% did.
- Recommendation: send a win-back email and offer to the At risk segment (655 customers, 12% of sales).

## Limitations
- Cohorts mean "first purchase seen in this data", not true acquisition date.
- Many customers are wholesalers, not individual shoppers.
- Rows with no customer ID were excluded. Exact duplicate rows were not removed.
- Customer 12346 is an outlier.
- RFM segment rules are my own choices.
- Monetary value is sales, not profit. Past spend describes history and is not a forecast of recovered revenue.
- The model mostly flags customers who are already quiet, so it confirms churn more than it catches it early.
- Model average precision on the holdout was 0.712, versus 0.674 for the recency-only rule and 0.523 for a base-rate guess. At the top 10% cutoff the simple recency rule did about as well. I did not run a significance test.
- Customer IDs in the dashboard come from the public dataset. Scores are model estimates on historical data.

## Tools
Python (pandas), Google Colab, Looker Studio.

## Files
- customer_retention_analysis.ipynb: the notebook
- Customer_Retention_and_Win-back_Analysis_(Online_Retail_II).pdf: dashboard export
