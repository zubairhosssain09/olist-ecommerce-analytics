# Olist-ecommerce-analytics (Power BI  + Excel)

## Goal
Finding what drives sales and customer ratings on an online marketplace, and turning that into an activation plan to grow both.

## Why these categories
I focused on five FMCG categories: health & beauty, baby, perfumery, food & drink, and diapers & hygiene.

## Data and tools
- Data: the public Olist Brazilian e-commerce dataset from Kaggle (2016–2018), 15,792 orders in the five categories
- Power BI: data cleaning in Power Query, a data model, DAX measures and a 4-page report
- Excel: 3 statistical tests with the Analysis ToolPak

## The report
1. Overview: revenue (2.13M), orders, rating (4.16), late delivery % (7.3%), revenue by category and by month
2. Sellers: top 10 sellers, revenue by seller state, active sellers (855), revenue per seller
3. Delivery & Reviews: late deliveries by month, delivery days by category, ratings for late vs on-time orders
4. Findings & Q1 activation plan

## Excel tests
1. t-test: late orders average 2.28 stars vs 4.37 on time (p < 0.05)
2. Regression: each extra delivery day costs about 0.05 stars (p < 0.05)
3. Regression: revenue grows about 8,150 a month (R² = 0.94, p < 0.05)

## Findings
1. Late deliveries hurt ratings.
2. A few sellers carry the business: the top 10 sellers bring about 34% of revenue.
3. Revenue is growing steadily (based on the regression model, R² = 0.94): Jan–Aug 2018 is up 178% on Jan–Aug 2017.

## Activation plan
1. Keep our top sellers with a loyalty discount tied to on-time delivery and good ratings.
2. Fix late delivery by tracking late % for every seller, starting with baby (slowest at 12.2 days). Delivering 3 days faster is expected to add about 0.15 stars.
3. Back each category for its role: lead with health & beauty (59% of revenue), run gift campaigns for baby and perfumery, and grow food & drink.

## Files
- Power BI report (.pbix): the full report with the data model and measures
- Excel file: the 3 tests (t-test and 2 regressions) with their results
- Report PDF: the 4 report pages, for viewing without Power BI

## Limits
No cost or profit data. 2016 has very few orders. Revenue flattened from March 2018, so the trend may overstate growth. Delivery days explain only about 13% of ratings.

## Screenshots
- [Overview](1.%20Overview.png)
- [Sellers](2.%20Sellers.png)
- [Delivery & Reviews](3.%20Delivery%20%26%20Reviews.png)
- [Findings & Q1 activation](4.%20Findings%20%26%20Q1%20activation.png)
