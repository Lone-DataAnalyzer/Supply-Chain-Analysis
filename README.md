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
The code and image below provide insight to which supplier has a high defect rate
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
