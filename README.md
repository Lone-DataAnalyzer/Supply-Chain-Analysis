# Supply Demand Analysis for Lead Times, Costs, and Bottlenecks
Analyzed supply chain performance across suppliers, products, and locations to identify bottlenecks and recommend ways to improve on-time delivery.

<img width="788" height="443" alt="supply_chain_img" src="https://github.com/user-attachments/assets/017f64cf-fce9-4c7d-988b-5fa335e1e119" />


**Tools used:** MySQL Workbench, Microsoft Excel

[Dataset used](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)

[SQL Analysis code](https://github.com/Lone-DataAnalyzer/Supply-Chain-Analysis/blob/main/Supply%20Chain%20SQL%20Code)

**Business problem:** A beauty products company wants to know where its supply chain loses money. This SQL analysis of 100 products compares suppliers, product types, and transportation modes on revenue, cost, defect rates, and shipping time, to find which suppliers to review and which shipping options give the best value.

## Questions I Want to Answer from the Dataset:

## Which locations have the longest lead times?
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
