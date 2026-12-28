# Business Questions — Cosmetics Product Growth Analytics

## 1. Business Objective

Understand how users interact with the cosmetics cosmetics platform, identify friction in the purchase journey, and discover opportunities to improve product conversion and revenue.

## 2. Initial Dataset Understanding

The dataset records individual cosmetics events and contains:

- Event timestamp
- Event type
- Product and category identifiers
- Brand
- Product price
- User identifier
- Session identifier

## 3. Initial Analysis Areas

1. **Purchase funnel:** How many product views translate into cart additions and purchases?
2. **Cart abandonment:** At which stage do users leave the purchase journey?
3. **Product performance:** Which products and categories attract attention and generate purchases?
4. **User behaviour:** How do users interact with products within and across sessions?
5. **Time-based trends:** How do activity and purchases vary over time?

## 4. Questions to Validate

- Are all event types represented in the dataset?
- How much data is missing in important columns?
- Are user and session identifiers sufficiently populated?
- Does the dataset contain enough information to measure repeat purchases and conversion?

*These are initial hypotheses and analysis directions, not findings.*

## Objective

The objective of this notebook is to consolidate findings from the previous analytical notebooks and translate them into actionable business recommendations.

The analysis focuses on:
- Identifying major points of friction in the shopping funnel.
- Understanding temporal and price-related shopping patterns.
- Identifying high-performing and underperforming products and brands.
- Evaluating customer purchasing behaviour and customer segments.
- Recommending strategies to improve conversion, customer retention, and overall business performance.

## Key Business Problems Identified

### 1. Low Shopping Funnel Conversion
Only 1.67% of sessions with views resulted in a subsequent purchase in our sequential session funnel.

**Potential opportunity:** Improve product discovery, product descriptions, pricing transparency, and checkout experience.

### 2. Products with High Views but Low Purchases
Some products receive substantial viewing activity but generate very few purchase events.

**Potential opportunity:** Investigate product pricing, reviews, availability, product images, and customer expectations.

### 3. Customer Retention Opportunities
The RFM analysis identified 25,427 customers in the At Risk segment.

**Potential opportunity:** Use personalized offers, reminders, and targeted re-engagement campaigns to encourage repeat purchases.

### 4. Brand Performance Differences
Runail and Irisk recorded substantially higher purchase volumes than other leading brands.

**Potential opportunity:** Study successful brand characteristics and optimize product assortment and promotional strategies.

### 5. Short Shopping Sessions
A large proportion of sessions lasted less than one minute.

**Potential opportunity:** Improve landing pages, product recommendations, and navigation to help customers find relevant products more quickly.

## Key Business Insights

### 1. Shopping Funnel
The sequential session funnel shows an overall conversion rate of 1.67%. A significant proportion of sessions with views do not progress to cart activity, indicating an opportunity to improve product discovery and product-page experience.

### 2. Temporal Trends
November recorded the highest purchase activity, while December experienced a noticeable decline. Thursday recorded the highest number of purchase events among weekdays.

### 3. Product Performance
Several products attracted substantial viewing activity but generated relatively few purchases. These products could benefit from further investigation into pricing, product presentation, and customer preferences.

### 4. Brand Performance
Runail and Irisk recorded the highest purchase-event volumes among the analyzed brands, making them important candidates for further assortment and promotional analysis.

### 5. Customer Behaviour
RFM segmentation identified 16,422 Champions and 25,427 At Risk customers. This creates opportunities for customer retention, loyalty initiatives, and targeted re-engagement campaigns.

## Recommended Business Actions

| Priority | Recommendation | Expected Business Impact |
|---|---|---|
| High | Improve product pages and investigate funnel drop-offs. | Higher add-to-cart and purchase conversion |
| High | Launch targeted re-engagement campaigns for At Risk customers. | Improved customer retention |
| High | Investigate high-view, low-purchase products. | Better product performance |
| Medium | Strengthen assortment and promotional strategies for leading brands. | Improved product sales |
| Medium | Improve product discovery and navigation. | Better shopping experience |

### Measuring Success

The effectiveness of these recommendations should be evaluated using controlled experiments and appropriate KPIs, such as purchase conversion rate, repeat purchase rate, and average purchase value.