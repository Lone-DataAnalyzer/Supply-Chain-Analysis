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

**Insight:** Nearly half of products (45%) come through the two slowest locations, Kolkata (19.4 days, assuming that it goes by days) and Chennai (18.7 days). Kolkata takes 33% longer than Delhi, making it the first place to look for lead time improvements.

**Note:** Lead times are assumed to be in days; the dataset doesn't define the unit.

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

**Insight:** Supplier 4 fails the most inspections (66.7%, with no passes), about double the company-wide rate of 36%, and it accounts for a third of all failed products. It's the first supplier to audit.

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

**Insight:** Supplier 5 has the highest average defect rate (2.66), nearly 50% above Supplier 1 (1.80). Four of the five suppliers are above the 2.28 company average, so quality issues are widespread.

## Which Product Type generates the Most Revenue?
- Code
```mysql
select product_type,
	count(*) as total_product,
	round(sum(Revenue_generated),0) as total_revenue
from sc_table
group by Product_type
order by total_revenue desc;
```
- Result
<img width="343" height="93" alt="Screenshot 2026-12-11 153157" src="https://github.com/user-attachments/assets/fb5e9f19-560a-41ad-b41c-3083ab8a6688" />

**Insight:** Skincare generates the most revenue at $241,628, about 42% of the $577,605 total and roughly 50% more than cosmetics ($161,521). Part of that comes from range: skincare has the most products (40 of 100). Cosmetics has the fewest products (26) but the highest revenue per product (about $6,200 vs. $6,000 for skincare and $5,100 for haircare), so growing the cosmetics range may be worth testing.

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

**Insight:** Road is the best-value mode: it's the fastest (4.72 days) and costs less than average ($5.54). Air is both slower (5.12 days) and more expensive ($6.02) than Road, so it gives no advantage on average and its use should be reviewed. Sea is the cheapest ($4.97, about 10% below Road) but the slowest (7.12 days, about 51% longer than Road), which makes it suitable only for non-urgent shipments. Rail is slow and cheap, like Sea.

## Key Findings
- **Skincare is the top revenue earner:** $241,628, about 42% of the $577,605 total, with the most products (40 of 100).
- **Road is the best-value shipping mode:** the fastest (4.72 days) and below the average cost ($5.54). Air is both slower (5.12 days) and more expensive ($6.02). Sea is the cheapest ($4.97) but the slowest (7.12 days).
- **Supplier 4 has the worst inspection record:** 12 of its 18 products failed and none passed, a 66.7% fail rate vs. 36% company-wide. Its haircare line is also flagged high cost and high risk.
- **Quality issues are widespread:** four of five suppliers have above-average defect rates. Supplier 5 is highest (2.66) and Supplier 1 lowest (1.80), against a 2.28 average.
- **Kolkata has the longest lead times (19.4 days),** about 5 days longer than Delhi (14.6), and handles the most products (25).
- **41 of 100 products are still pending inspection,** so quality results are incomplete.

## Recommendations
1. **Audit Supplier 4 first.** It appears in both the inspection and cost/defect analysis as the biggest concern.
2. **Default to Road shipping.** Review Air spending, since it costs more without being faster on average, and use Sea only for non-urgent orders.
3. **Investigate lead times in Kolkata and Chennai** to find out whether suppliers or logistics cause the delay.
4. **Finish the pending inspections** before making final supplier decisions.
5. **Prioritize skincare** in supply planning and test whether expanding cosmetics is worthwhile, since it earns the most revenue per product.

## Conclusion
This analysis of 100 products shows that the biggest supply chain risks come from a few suppliers and shipping choices, not from the product mix. Fixing Supplier 4 and defaulting to Road shipping would address the clearest problems.
