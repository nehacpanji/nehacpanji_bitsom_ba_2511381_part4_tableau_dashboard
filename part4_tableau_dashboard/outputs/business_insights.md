### Business Insights

## Overview

The following calculated fields were created in Tableau to support business analysis and support decision-making. 

| Calculated Field |           Tableau Formula          |                    Business Purpose                   |
|------------------|------------------------------------|-------------------------------------------------------|
| Profit Margin    | SUM([PROFIT])/SUM([SALES])         | Measures the percentage of profit from the            |
|                  |                                    | revenue. Higher value indicates higher profitability. |
| Cost             | SUM([SALES]) - SUM([PROFIT])       | To estimate the cost incurred to generate sales by    |
|                  |                                    | subtracting profit from sales                         |
| Average order    |SUM([SALES]) / COUNTD([Order ID])   | To calculated average revenue from each order, which  |
| value            |                                    | helps in understanding customer purchasing behaviour  |
| Return Rate      | SUM([Return Flag]) /               | Indicates the rate at which orders are returned       |
|                  |         COUNTD([Order ID])         | relative to unique orders processed                   |
|Shipping Delay    | IF [Delivery Days] <= 2 THEN       | Categorizes deliveries into Fast, Standard, and       |                    
| Bucket           | "Fast Delivery" ELSEIF             | Delayed groups for shipping performance analysis.     |
|                  | [Delivery Days] <= 5 THEN          |                                                       |
|                  | "Standard Delivery"  ELSE          |                                                       |
|                  | "Delayed Delivery" END             |                                                       |
|------------------|------------------------------------|-------------------------------------------------------|

### Business Interpretation

## Profit Margin
Profit Margin measures how efficiently the business converts sales into profit. A higher profit margin indicates stronger financial performance and better cost management for the company.

## Cost
Cost estimates the expenses incurred to generate sales by subtracting profit from sales. This metric helps in evaluating operational efficiency and profitability.

## Average Order Value
Average Order Value represents the average revenue earned from each customer order. It helps us to assess customer purchasing behavior and supports pricing and marketing strategies to improve profits.

## Return Rate
Return Rate indicates the rate at which orders are returned. Higher return rates indicates product quality issues, customer dissatisfaction, or fulfillment problems.

## Shipping Delay Bucket
Shipping Delay Bucket classifies deliveries into Fast Delivery, Standard Delivery, and Delayed Delivery based on the number of delivery days. This categorization helps us to monitor logistics performance and identify opportunities to improve delivery efficiency.

# Summary
These calculated fields provide the foundation for the executive dashboard by enabling profitability analysis, cost estimation,  return monitoring, customer spending evaluation, and shipping performance assessment. Together, they help in data-driven decision-making for retail leadership.

## Task 8: Write Business Insights
## Overview
The executive dashboard provides insights into sales performance, customer behavior, profitability, discount strategy, shipping efficiency and return patterns. The following observations are based on the Tableau dashboard and the underlying dataset.

## Insight 1 : Sales Trend

**Observation**
Sales remain relatively stable throughout the year, with noticeable peaks during February and October, while April records the lowest monthly sales.

**Data Evidence**
February Sales: ₹20.34 Million
October Sales: ₹19.84 Million
April Sales: ₹15.21 Million

**Business Interpretation**
Sales demonstrate a seasonal trend, with demand increasing during some periods and declining during others.

**Recommended Action**
To plan promotional campaigns and inventory restocking before peak demands, while evaluating operational and market factors that may have contributed to lower sales in April.

## Insight 2 : Regional Performance
**Observation**

The *South* region records the highest sales and profit among all regions, making it the strongest-performing market.

**Data Evidence**
- Total Sales (South): ₹64.69 million
- Total Profit (South): ₹9.99 million
- South region outperforms the North, East, and West regions in both revenue generation and profitability.

**Business Interpretation**
The strong performance of the South region indicates effective market penetration, strong customer demand, or successful operational and sales strategies. It represents key contribution to the company's overall financial performance.

**Recommended Action**
To analyze the factors that drive the South region's success—such as marketing initiatives, product mix, pricing strategies, and customer engagement—and adapt these best practices to improve performance in lower-performing regions.

## Insight 3 : Category and Sub-Category Profitability
**Observation**
The Technology category is more profitable than the other product categories.

**Data Evidence**
- Technology Profit: ₹28.04 Million
- Furniture Profit: ₹3.56 Million
- Office Supplies Profit: ₹1.71 Million

Among sub-categories, Copiers generate the highest profit at approximately ₹7.31 Million.

**Business Interpretation**
Technology products recorded the largest contribution to company profits, making them the key profit driver.

**Recommended Action**
Increase investment in Technology products while reviewing pricing and product mix for Furniture and Office Supplies to improve profitability.

## Insight 4 : Customer Segment Behavior
**Observation**
The Home Office customer segment contributes the highest total sales.

**Data Evidence**
- Home Office Sales: ₹74.50 Million
- Consumer Sales: ₹71.89 Million
- Corporate Sales: ₹70.63 Million

**Business Interpretation**
Home Office customers indicate the most valuable customer segment in terms of revenue generation.

**Recommended Action**
To focus on targeted marketing and loyalty programs to maintain strong relationships with Home Office customers, while developing initiatives to drive growth in the Corporate and Consumer segments.

## Insight 5 – Discount Impact
**Observation**
As discount levels increase, average profit tends to decrease, eventually becoming negative at the highest discount category.

**Data Evidence**
- 0% Discount Average Profit: ₹13,203
- 25% Discount Average Profit: ₹3,113
- 35% Discount Average Profit: −₹1,601

**Business Interpretation**
Excessive discounting will significantly reduce profitability and may lead to financial losses.

**Recommended Action**
To review discount policies and limit high-discount promotions unless they are supported by increased sales volume or strategic objectives.

## Insight 6 : Shipping Performance
**Observation**
Delivery time varies considerably across shipping modes.

**Data Evidence**
Average Delivery Days:

- Same Day: 0.40 Days
- First Class: 1.77 Days
- Second Class: 2.68 Days
- Standard Class: 4.71 Days

**Business Interpretation**
Premium shipping services consistently deliveries orders quickly, where as Standard Class has the longest delivery times.

**Recommended Action**
Monitoring the Standard Class deliveries to improve operational efficiency and while encouraging customers who are having urgent orders to select premium shipping options.

## Insight 7 : Return Pattern
**Observation**
The Furniture category has the highest product return rate.

**Data Evidence**
Return Rates:

- Furniture: 7.67%
- Office Supplies: 3.65%
- Technology: 3.03%
The East region records the highest regional return rate at approx 4.91%.

**Business Interpretation**
It is observed that Furniture products are returned more frequently than other categories, which highlights potential issues related to product quality, customer expectations, or shipping.

**Recommended Action**
To conduct a detailed analysis of Furniture returns to identify common issues and implement corrective actions such as quality improvements or enhanced product descriptions.

## Insight 8 : Business Risk and Opportunity
**Observation**
The dashboard highlights a significant opportunity to increase profitability by combining strong-performing regions with high-margin product categories while controlling discounts and returns.

**Data Evidence**
- Overall Sales: ₹217.02 Million
- Overall Profit: ₹33.31 Million
- Profit Margin: 15.35%
- South region is the highest-performing region.
- Technology is the highest-profit category.
- Furniture has the highest return rate.
- Discounts above 30% substantially reduce profitability.

**Business Interpretation**
The business is financially doing good and is quite healthy, but we can further improve profitability by focusing on high-performing regions and products while reducing unnecessary discounts and minimizing product returns. Also, we can focus on low performing regions and try to rework on stratergies to improve sales and profits.

**Recommended Action**
Prioritizing Technology product expansion in high-performing regions, optimize discount strategies, and implement return-reduction initiatives for Furniture products to maximize long-term profitability.

## Executive Summary
The dashboard indicates that the business maintains strong performance overall with **₹217.02** Million in sales and a **15.35%** profit margin. Technology products and the South region are the key contributors to profitability, while Furniture returns and aggressive discounting represent the greatest operational risks. By strengthening successful product lines, improving regional strategies, optimizing discounts, and reducing returns, leadership can further enhance revenue growth and overall profitability of the business.