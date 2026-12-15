# 📊 Retail Sales Performance Analysis

## 📌 Problem Statement
Retail sales data needed to be analyzed to understand which regions and product categories were performing well and which were declining, in order to guide business and inventory decisions.

## 🎯 Objective
Analyze retail sales data end-to-end, from raw data cleaning to an interactive dashboard, to identify trends, top and bottom performing regions and categories, and provide data-backed recommendations.

## 📊 Dashboard Preview

![Retail sales Power BI dashboard](images/dashboard_overview.png.png)

📂 [Download the .pbix file](https://github.com/Kartik-Dogra229/retail-sales-dashboard/blob/main/PowerBI/Sales_Dashboard.pbix)

## 🗂️ Dataset
- **File:** `data/raw/retail_sales_raw.csv`
- **Source:** Provided during training
- **Rows:** 2,100 | **Columns:** 8

## 🛠️ Tools Used
- **SQL**: data extraction and aggregation
- **Python** (Pandas, Matplotlib, Seaborn): cleaning and exploratory data analysis
- **Power BI**: interactive dashboard

## 🔄 Project Workflow
1. Collected and reviewed raw sales data
2. Wrote SQL queries to aggregate revenue by region and identify top products
3. Cleaned and explored the data in Python (nulls, duplicates, trends, visualizations)
4. Built an interactive Power BI dashboard to visualize KPIs and trends

## 🧮 SQL Analysis
- Calculated total revenue by region
- Identified top-performing products by profit margin using ranking

👉 [View SQL file](https://github.com/Kartik-Dogra229/retail-sales-dashboard/blob/main/SQL/sales_analysis_queries.sql)

## 🐍 Python Analysis
- Cleaned the raw dataset (handled missing values and duplicates)
- Explored sales trends and category performance with visualizations

👉 [View notebook](https://github.com/Kartik-Dogra229/retail-sales-dashboard/blob/main/Python/data_cleaning_eda.ipynb)

## 💡 Key Insights
- **Revenue is customer-concentrated:** the top 10 customers (of 70 identified) drive **41%** of total revenue, a retention risk if any are lost.
- **Repeat purchase rate is low, at 8.6%.** Most customers in this window bought only once, reinforcing the concentration risk above.
- **Products are broadly spread:** the top 10 products account for only ~20% of revenue, so this isn't a single-hero-product business.
- **Revenue is heavily UK-concentrated (89%),** with Norway a distant second. This is worth flagging as either an intentional market focus or an unexplored growth gap.

## ✅ Business Recommendations
1. Build a retention program targeting top customers (top 10 = 41% of revenue).
2. Investigate why the repeat purchase rate is low (8.6%).
3. Push guest checkouts to create accounts (26% currently untracked).
4. Decide whether UK-heavy revenue (89%) is intentional or a growth gap.
5. Keep marketing spend spread across products, not concentrated on a few.

## 🚀 Future Improvements
- Automate dashboard refresh with scheduled data updates
- Expand analysis with customer segmentation

## 📬 Contact
**Kartik Dogra** | [LinkedIn](https://www.linkedin.com/in/kartik-dogra-120019416) | kartikdogra229720@gmail.com
