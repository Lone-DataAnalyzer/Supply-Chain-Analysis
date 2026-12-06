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
