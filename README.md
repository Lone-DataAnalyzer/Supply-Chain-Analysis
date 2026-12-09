# Supply Demand Analysis for Lead Times, Costs, and Bottlenecks
Analyzed supply chain performance across suppliers, products, and locations to identify bottlenecks and recommend ways to improve on-time delivery.
##
## Business Problem
A skincare, haircare, and cosmetics company sources from 5 suppliers, ships through 3 carriers across 4 transportation modes, and sells to customers across India. Quality failures, slow lead times, and rising shipping and transportation costs eat into the revenue each product generates. This SQL analysis of 100 products answers:

- Which product types and SKUs generate the most revenue, and how does that compare to what it costs to make and ship them?
- Which suppliers have the highest defect rates and the most failed inspections?
- Which carriers, transportation modes, and routes are the slowest or most expensive?
- Where do stock levels and order quantities fall out of line with the number of products sold?
- Which locations have the longest lead times?

The goal is to find where the supply chain loses time and money, and to recommend which suppliers, carriers, and routes to prioritize or fix.
##
## Dataset
This project uses a publicly available dataset from kaggle by Harsh Signh

Dataset:https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis
##
## Exploratory Data
The analysis included:

- Checking for missing values
- Reviewing data types
- Exploring relationships between variables
##
## Which suppliers have the highest average defect rate?
```sql
SELECT Supplier_name,
       ROUND(AVG(Defect_rates), 2) AS avg_defect_rate,
       COUNT(*) AS products
FROM supply_chain
GROUP BY Supplier_name
ORDER BY avg_defect_rate DESC;
```
<img width="346" height="132" alt="Highest defect rate per supplier" src="https://github.com/user-attachments/assets/517d3eb5-48d5-4e17-9792-fdd4ee5fdd62" />

**Insight:** Supplier 5 has the highest defect rate (2.66%), so it's the first one to review.
##
### Which transportation modes are fast and cheap?
```sql
select  Transportation_modes, 
	count(*) as total_products,
	round(avg(shipping_times),2) as avg_ship_time,
    round(avg(shipping_costs),2) as avg_ship_cost,
	case
		when avg(shipping_times) <= 5.55 and avg(shipping_costs) <= 5.75 then 'fast & cheap'
        when avg(shipping_times) <= 5.55 and avg(shipping_costs) > 5.75 then 'fast & expensive'
        when avg(shipping_times) > 5.55 and avg(shipping_costs) <= 5.75 then 'slow & cheap'
        else 'slow & expensive'
	end as time_cost_tier
from sc_table
group by Transportation_modes
order by avg_ship_time;
```
<img width="627" height="110" alt="Shipping time and cost by transportation mode" src="https://github.com/user-attachments/assets/fae87b28-04e0-4f0b-a60a-f17629749899" />

**Insight:** Road is the best balance, averaging 4.72 days at $5.54 per shipment. Air is nearly as fast but costs about $0.48 more per shipment, and Sea saves about $0.57 compared to Road but adds roughly 2.4 days. Use Road as the default and reserve Air for urgent orders.
##
## Which product type earns the most revenue?
```sql
SELECT
    product_type,
    SUM(number_of_products_sold)                  AS total_units_sold,
    ROUND(SUM(revenue_generated), 0)              AS total_revenue,
    ROUND(100 * SUM(revenue_generated)
          / SUM(SUM(revenue_generated)) OVER (), 1) AS pct_of_total_revenue
FROM sc_table
GROUP BY product_type
ORDER BY total_revenue DESC;
```
<img width="517" height="101" alt="Total_revenue_of_units_sold_by_product_type" src="https://github.com/user-attachments/assets/32ed6cd4-d28c-42f2-b50e-cc0e145a1ea8" />

**Insight:** Skincare generates the most revenue (about 42% of the total, $241,628) because it has the most products and the highest unit sales. Cosmetics has the fewest products but earns the most revenue per product, so it may be worth expanding.
##
## 
```sql
SELECT
    supplier_name,
    product_type,
    ROUND(AVG(manufacturing_costs), 2) AS avg_mfg_cost,
    ROUND(AVG(shipping_costs), 2)      AS avg_ship_cost,
    ROUND(AVG(defect_rates), 2)        AS avg_defect_rate,
    COUNT(*)                           AS total_products,
    CASE
        WHEN AVG(defect_rates) > 2.5 AND AVG(manufacturing_costs) > 50 THEN 'high cost & high risk'
        WHEN AVG(defect_rates) > 2.5 THEN 'quality risk'
        WHEN AVG(manufacturing_costs) > 50 THEN 'high cost'
        ELSE 'optimal'
    END AS supplier_risk_tier
FROM sc_table
GROUP BY supplier_name, product_type
ORDER BY avg_mfg_cost DESC, avg_defect_rate DESC;
```
