# Cosmetics Customer & Product Analytics

An end-to-end data analytics project focused on understanding customer behaviour, shopping funnel performance, product trends, and customer segmentation using approximately 19.58 million event records.

## Project Overview

The project analyzes a cosmetics based company's transaction-event data to identify conversion bottlenecks, understand customer purchasing patterns, evaluate product and brand performance, and derive actionable business recommendations.

The analysis covers customer interactions across four event types:
- View
- Add to Cart
- Remove from Cart
- Purchase

The ultimate goal is to transform raw event data into meaningful business insights that can support better conversion optimization, customer retention, and product strategy.

## Business Objectives

- Analyze the shopping funnel and identify major conversion drop-offs.
- Understand shopping activity across different months and weekdays.
- Examine product price distribution and session behaviour.
- Identify high-performing products and brands.
- Analyze customer purchase frequency and repeat purchasing behaviour.
- Segment customers using RFM analysis.
- Develop actionable business recommendations.

## Dataset Overview

| Attribute | Details |
|---|---|
| Dataset Type | Cosmetics Event Data |
| Observation Period | October 2019 – February 2020 |
| Total Events | Approximately 19.58 million |
| Unique Customers | Approximately 1.6 million users |
| Unique Products | Approximately 54.5K |
| Unique Sessions | Approximately 4.54 million |
| Event Types | View, Cart, Remove from Cart, Purchase |

The dataset contains event timestamps, customer IDs, product IDs, categories, brands, prices, and session identifiers.

## Tools & Technologies

- **Python:** Data analysis and manipulation.
- **Pandas:** Data processing and analysis.
- **DuckDB:** Efficient SQL queries over large datasets.
- **SQL:** Data exploration, aggregation, funnel analysis, and segmentation.
- **Matplotlib & Seaborn:** Data visualization.
- **Jupyter Notebook:** Analytical workflow and documentation.

## Project Workflow

The project is organized into six analytical notebooks.

| Notebook | Description |
|---|---|
| 01 – Data Loading & Exploration | Dataset inspection, schema understanding, and exploratory analysis. |
| 02 – Data Cleaning | Missing-value handling, data validation, and cleaned dataset creation. |
| 03 – Funnel & Conversion Analysis | Shopping funnel, conversion rates, and abandonment analysis. |
| 04 – Temporal, Price & Session Analysis | Monthly trends, weekday activity, price distribution, and session behaviour. |
| 05 – Product & Customer Analysis | Product performance, brand analysis, purchase frequency, and RFM segmentation. |
| 06 – Business Insights & Recommendations | Consolidated findings and actionable business recommendations. |

## Key Findings

### 1. Shopping Funnel
- The sequential session funnel recorded an overall conversion rate of approximately 1.67%.
- Significant drop-offs were observed between product views, cart activity, and purchases.
- Improving product discovery and reducing friction in the shopping journey represent potential opportunities.

### 2. Temporal Analysis
- November recorded the highest purchase activity during the observation period.
- December experienced a noticeable decline in shopping activity.
- Thursday recorded the highest purchase-event volume among weekdays.

### 3. Product & Brand Performance
- Several highly viewed products generated relatively few purchase events.
- Runail recorded approximately 111K purchase events, followed by Irisk with approximately 74K.
- Product-level and brand-level performance differences provide opportunities for assortment and promotional optimization.

### 4. Customer Analysis
- 110,518 unique purchasing customers were identified.
- The largest purchase-frequency segment consisted of customers with 2–5 purchase events.
- RFM analysis identified 16,422 Champions and 25,427 At Risk customers.
- These segments provide opportunities for targeted retention and re-engagement strategies.

## Business Recommendations

1. **Conversion Optimization:** Investigate shopping funnel drop-offs and improve product pages and checkout experience.
2. **Product Optimization:** Investigate products with high viewing activity but low purchase activity.
3. **Customer Retention:** Develop targeted re-engagement campaigns for At Risk customers.
4. **Brand Strategy:** Study high-performing brands to improve product assortment and promotional decisions.
5. **Customer Experience:** Improve product discovery and navigation to encourage deeper shopping engagement.

These recommendations should be evaluated through controlled experiments and relevant business KPIs.

## Project Structure

```text
ShopPulse/
│
├── dashboard/
│   └── dashboard.png
│
├── data/
│   ├── raw/
│   ├── processed/
│   ├── cleaned_cosmetics.parquet
│   └── cosmetics.parquet
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_Funnel_&_Conversion_Analysis.ipynb
│   ├── 04_Temporal_Price_&_Session_Analysis.ipynb
│   ├── 05_Product_&_Customer_Analysis.ipynb
│   └── 06_Business_Insights_&_Recommendations.ipynb
│
├── reports/
│   ├── Business_Insights.md
│   ├── Executive_Summary.md
│   └── Executive_Summary.pdf
│
├── .gitignore
└── README.md
```

## Important Analytical Considerations

- Event-based ratios are not equivalent to unique-customer conversion probabilities.
- Purchase events are used as a proxy for purchase activity and may not represent distinct orders.
- Monetary value in RFM analysis is calculated using recorded purchase-event prices and is not verified revenue.
- The dataset's price currency or unit has not been established.
- RFM segments are based on the observed dataset period and relative customer scores.

## Conclusion

This project demonstrates an end-to-end analytical workflow, from large-scale event data exploration and cleaning to SQL-based analysis, customer segmentation, visualization, and business recommendations.

It highlights how data analytics can help businesses understand customer behaviour, identify conversion opportunities, and make more informed product and marketing decisions.

## Author

**Devansh Singh**
B.Tech IIT Guwahati