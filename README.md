# Supply Demand Analysis for Lead Times, Costs, and Bottlenecks
Analyzed supply chain performance across suppliers, products, and locations to identify bottlenecks and recommend ways to improve on-time delivery.

<img width="788" height="443" alt="supply_chain_img" src="https://github.com/user-attachments/assets/017f64cf-fce9-4c7d-988b-5fa335e1e119" />


**Tools used:** MySQL Workbench, Microsoft Excel

[Dataset used](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)

[SQL Analysis code](https://github.com/Lone-DataAnalyzer/Supply-Chain-Analysis/blob/main/Supply%20Chain%20SQL%20Code)

**Business problem:** A beauty products company wants to know where its supply chain loses money. This SQL analysis of 100 products compares suppliers, product types, and transportation modes on revenue, cost, defect rates, and shipping time, to find which suppliers to review and which shipping options give the best value.

## Questions I Want to Answer from the Dataset:

## Which locations have the longest Average lead times?
- Code
```mysql
select Location,
  round(avg(Lead_time),2) as avg_lead_time,
  count(*) as total_products
from sc_table
group by Location
order by avg_lead_time desc;
```
- Result
<img width="325" height="131" alt="Screenshot 2026-12-09 190140" src="https://github.com/user-attachments/assets/8c296366-a7fe-4988-bd4f-7fbbd8a716ca" />

**Insight:** Kolkata and Chennai have the longest lead times (19.4 and 18.7 days), both above the 17.1-day average across all locations, and together they handle 45% of the products. Kolkata takes about 5 days (33%) longer than Delhi (14.6 days). The company should look into whether the delay at Kolkata comes from its suppliers or its logistics, and consider moving some volume to faster locations like Delhi or Mumbai.
  
## Which Suppliers Fail the Most Inspections?
- Code
```mysql
select Supplier_name,
	count(*) as total_products,
    sum(case when Inspection_results = 'Fail' then 1 else 0 end) as 'failed',
    sum(case when Inspection_results = 'Pass' then 1 else 0 end) as 'passed',
    sum(case when Inspection_results = 'Pending' then 1 else 0 end) as 'pending',
    round(100 * sum(case when Inspection_results = 'Fail' then 1 else 0 end)/count(*),1) as 'fail_pct'
from sc_table
group by Supplier_name
order by fail_pct desc;
```
- Result
<img width="507" height="132" alt="Screenshot 2026-12-10 115640" src="https://github.com/user-attachments/assets/d371a637-52c8-4aee-be44-aae3982a5c33" />

**Insight:**

## Which Supplier Has the Highest Defect Rate?
- Code
```mysql
select Supplier_name,
	count(*) as total_products,
	Round(avg(Defect_rates),2) as avg_defect_rate
from sc_table
group by Supplier_name
order by avg_defect_rate desc;
```
- Result
<img width="376" height="130" alt="Screenshot 2026-12-10 123944" src="https://github.com/user-attachments/assets/75b5a8c4-51a5-4694-adfd-e41205ba8604" />

**Insight:**

## Which Product type Generates The Most Revenue?
- Code
```mysql
select distinct(product_type),
	round(sum(Revenue_generated),0) as total_revenue
from sc_table
group by Product_type
order by total_revenue desc;
```
- Result
<img width="237" height="90" alt="Screenshot 2026-12-11 141133" src="https://github.com/user-attachments/assets/380546d2-fd95-4eb9-8b10-dc949796e881" />

**Insight:**

## Which Transportation mode is Fast & Cheap vs Slow & Expensive?
- Code
```mysql
select Transportation_modes,
	count(*) as total_products,
	round(avg(Shipping_costs),2) as avg_ship_cost,
	round(avg(Shipping_times),2) as avg_ship_time,
case
	WHEN AVG(shipping_times) <= 5.75 AND AVG(shipping_costs) <= 5.55 THEN 'fast & cheap'
	WHEN AVG(shipping_times) <= 5.75 AND AVG(shipping_costs) >  5.55 THEN 'fast & expensive'
	WHEN AVG(shipping_times) >  5.75 AND AVG(shipping_costs) <= 5.55 THEN 'slow & cheap'
	ELSE 'slow & expensive'
    END AS time_cost_tier
from sc_table
group by transportation_modes
order by avg_ship_time desc;
```
- Result
<img width="627" height="110" alt="Screenshot 2026-12-11 150436" src="https://github.com/user-attachments/assets/7422ed5c-fd4f-4bfd-9f0b-f0e7e9eca4c6" />

**Insight:**
