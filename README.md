# Business-Performance-Dashboard-
An interactive Power BI dashboard built on the classic **AdventureWorks** dataset, analyzing global sales, profit, and customer performance across regions, products, and time.


---

## 📌 Project Overview

AdventureWorks is a fictional multinational bike and cycling accessories manufacturer, and its dataset is a widely used benchmark for BI and analytics projects. This dashboard goes beyond raw sales figures to answer *where* profit is coming from, *what* is driving sales growth, and *which* products, regions, and customer segments matter most.

The model is built from **6 relational tables** covering ~60,000 internet sales transactions, 18,000+ customers, 600+ products, and sales territories across 6 countries.

---

## 🎯 Business Objectives

- Provide leadership with a real-time view of total sales, profit, and profit margin
- Break down profitability by country/region to guide market investment decisions
- Identify which products and product classes drive the most order volume
- Understand what factors most strongly influence sales growth using AI-driven key influencer analysis
- Track sales trends over time, including forecasting future performance
- Support customer segmentation and demand planning by geography and style/class

---

## ✨ Features

### Business Performance Page
- KPI cards: **Profit Margin (0.41)**, **Total Profit (12.08M)**, **Total Sales (29.36M)**, **Adjusted Sales (35.52M)**
- Sales Increase (%) parameter slider for what-if scenario analysis
- Gender filter (F / M)
- Decomposition tree: Sales Amount broken down by Product Key, Country Region Code, and Year
- Total profit by Country Region Code (bar chart comparing US, AU, GB, DE, FR, CA)
- Total sales amount by year and month, including a **forecast band** projecting future trends

### Product & Influencer Analysis Page
- Total order quantity by product class (donut chart)
- Quantity sold per sales territory country, broken down by style
- **Key Influencers** visual: identifies what drives SalesAmount to increase (e.g. Country Region Code = AU)
- **Top Segments** view for grouping high-value customer/sales segments
- Toggle to isolate only statistically significant influencers

---

## 🗂️ Dataset

Source file: `AdventureWorks.xlsx` (star-schema data model)

| Table | Description | Approx. Rows |
|---|---|---|
| `FactInternetSales` | Core sales transactions (order quantity, unit price, sales amount, tax, freight, discounts) | ~60,400 |
| `DimProduct` | Product details (name, cost, list price, color, size, class, style, model) | ~607 |
| `DimCustomer` | Customer demographics (gender, income, education, occupation, marital status) | ~18,485 |
| `DimGeography` | City, state, country, and postal code mapped to sales territory | ~656 |
| `DimSalesTerritory` | Sales territory region, country, and group (e.g. North America) | 12 |
| `DimDate` | Full calendar and fiscal date dimension (2005 onward) | ~2,192 |


---

## 🛠️ Tools Used

- **Power BI Desktop** – data modeling, DAX measures, and report design
- **Power Query** – data transformation and star-schema relationships
- **DAX** – KPI measures (Profit Margin, Adjusted Sales, YoY trends)
- **Power BI Forecasting** – time series forecast on the sales trend line
- **Power BI Key Influencers & Decomposition Tree** – AI-assisted root-cause analysis
- **Excel** – source data (AdventureWorks star schema)

---

## 📊 Insights

- The **United States** is the largest profit contributor at 3.9M, nearly identical to **Australia** at 3.7M — together these two markets dominate total profit
- **Germany, France, and Canada** each contribute roughly 0.8M–1.2M in profit, representing a long tail of smaller but stable markets
- SalesAmount is significantly more likely to increase when the **Country Region Code is AU** — Australia is a key positive driver of sales performance, not just a top revenue market
- A single product class accounts for **64.4%** of total order quantity, showing heavy concentration in one category
- The **United States** leads in quantity sold per style, followed by Australia, Canada, UK, Germany, and France
- Sales grew steadily from 2005 through mid-2007 before flattening, with the forecast band showing a wide range of uncertainty for late 2007–2008 — useful for flagging where actuals should be monitored closely

---

## 📸 Preview


<img width="959" height="545" alt="Screenshot 2026-07-13 070147" src="https://github.com/user-attachments/assets/4eb9acc3-53e9-47c2-9ac5-17e8a1361b9b" />

<img width="953" height="538" alt="Screenshot 2026-07-13 070746" src="https://github.com/user-attachments/assets/54aab04c-7d30-4895-a56e-54e579714489" />

---
## 👤 Author
**Christiana Gyemfua Sarkodie**

**Accounting Graduate| Data Analyst**





