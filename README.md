# Supply Chain Management Dashboard (Power BI)

An interactive, 4-page **Microsoft Power BI** dashboard providing end-to-end visibility across procurement, manufacturing & quality control, inventory & logistics, and sales & customer analytics. Built to help operations managers and business analysts track KPIs, identify bottlenecks, and make faster data-backed decisions.

---

## Dashboard Overview

The report is structured around the complete supply chain flow using a built-in **Page Navigator** and dynamic product-type slicers (*Cosmetics*, *Haircare*, *Skincare*):

### 1. Supply Overview
* **Key KPIs:** Ordered Quantity, Average Lead Time (Supplier & Manufacturing), Total Cost, Average Defect Rate
* **Insights:**
  * Supplier performance across products supplied, lead days, quantity, and revenue generation
  * Price comparison by product category and supplier to identify the best value vendors
  * Total supplier cost broken down by location

### 2. Manufacturing & Quality Control
* **Key KPIs:** Production Volume, Manufacturing Cost, Production Efficiency, Average Lead Time, Average Defect Rate
* **Insights:**
  * SKU-level production volume vs. target volume to flag over/under-performing lines
  * Defect rates by supplier and inspection results
  * Correlation analysis between production volume and defect rate

### 3. Inventory & Logistics
* **Key KPIs:** Stock Health Index, Order Fulfillment Rate, Production Volume, Production Efficiency
* **Insights:**
  * Share of volume delivered across routes and transportation modes (*Air, Rail, Road, Sea*)
  * Dynamic KPI toggle (Total Volume vs. Total Cost) across shipping carriers (*Carrier A, B, C*)
  * SKU order health table tracking ordered quantity, current stock level, availability %, and status (*Optimal* vs. *Critical*) with top-N filtering

### 4. Sales & Customers
* **Key KPIs:** Sold Quantity, Total Cost, Revenue, Profit, Cost Margin, Profit Margin
* **Insights:**
  * Dynamic metric switcher (*Quantity, Revenue, Cost, Profit, Profit Margin*)
  * Revenue and customer breakdown by gender (*Female, Male, Non-binary, Unknown*) and location/region

---

## Tools & Technologies
* **Microsoft Power BI** (Interactive Dashboards, DAX Measures, Dynamic Slicers, Page Navigation)
* **Data Modeling & Analytics** (KPI Tracking, Supply Chain & QC Metrics)

---
Dataset:<https://github.com/LaibaaQureshi/SupplyChain-Management/blob/main/SupplyChainDataset.xlsx>
<br>
Report:<https://app.powerbi.com/view?r=eyJrIjoiN2JkYThmNmItYzY4NS00MjRjLWI0NTYtNjhiMzhiY2UyMWU0IiwidCI6ImQxZjE0MzQ4LWYxYjUtNGEwOS1hYzk5LTdlYmYyMTNjYmM4MSIsImMiOjEwfQ%3D%3D>
<br>
Dashboard Snip:<https://github.com/LaibaaQureshi/SupplyChain-Management/tree/main/Snip>


---

## Acknowledgements
Project concept and dataset inspired by [Procurement, Supply Chain & Logistics Management Dashboard in Power BI](http://www.youtube.com/watch?v=rPo5ilfnOz8) by *Zefas Bi and Analytics*.
