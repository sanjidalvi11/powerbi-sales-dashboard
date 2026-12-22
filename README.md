# 📊 Beverage Sales Performance Dashboard (Power BI)

## 📌 Project Overview

This project presents an interactive Power BI dashboard that analyzes sales performance for a beverage brand shop. The dashboard provides insights into revenue, cost, profit, units sold, and monthly trends across different beverage brands and regions.

![Beverage Sales Performance Dashboard](sales-dashboard.png)

## 🎯 Objectives

- Analyze total revenue, total cost, and profit percentage
- Compare performance across beverage brands
- Track monthly revenue trends
- Identify top-performing and low-performing brands
- Enable data-driven decision making

## 📂 Dataset Information

The dashboard is built from beverage sales data with fields such as:

- Order ID
- Date
- Region
- Beverage Brand
- Category
- Sales Quantity
- Price per Unit
- Total Revenue
- Total Cost
- Profit

> Note: The source dataset is not included in this repository; the data is embedded in the `.pbix` file below.

## 📈 Key Performance Indicators (KPIs)

- Total Revenue: 8.20M
- Total Cost: 4.52M
- Profit %: 81.47%
- Total Quantity Sold: 3.21M
- Average Price: 2.57
- Number of Brands: 16
- Number of Categories: 3

## 📊 Visualizations Used

- KPI Cards – Revenue, Cost, Profit %, Quantity
- Bar Chart – Revenue by Beverage Brand
- Column Chart – Monthly Revenue Trend
- Donut Chart – Quantity Sold by Category
- Table – Brand-wise Performance Summary

## 🎛️ Filters & Interactivity

- Region Filter
- Beverage Brand Filter
- Category Filter
- Month Filter
- Interactive slicers for dynamic analysis

## 🧮 DAX Measures Created

- Total Revenue = SUM(Sales[Total Revenue])
- Total Cost = SUM(Sales[Total Cost])
- Total Profit = [Total Revenue] - [Total Cost]
- Profit % = DIVIDE([Total Profit], [Total Revenue])
- Total Quantity = SUM(Sales[Sales Quantity])
- Average Price = AVERAGE(Sales[Price per Unit])

## 💡 Key Insights

- Certain beverage brands contribute the highest share of total revenue
- Monthly revenue shows seasonal trends and fluctuations
- Profit percentage remains strong across most brands
- Category-wise analysis highlights best-selling beverage types

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Data Modeling & Visualization

## 📁 Project Structure

All files are in the root of this repository:

```text
powerbi-sales-dashboard/
├── sales_dashboard_2.pbix
├── sales-dashboard.png
├── .gitignore
└── README.md
```

## 🚀 How to Use

1. Download `sales_dashboard_2.pbix` from this repository
2. Open it in Power BI Desktop
3. Use the slicers (region, brand, category, month) to explore the dashboard

## 👤 Author

- Name: Sanjid Alvi
- Role: Aspiring Data Analyst
- GitHub: https://github.com/sanjidalvi11
- LinkedIn: https://www.linkedin.com/in/sanjid-alvi-3a6b9b3a9

## ⭐ Acknowledgements

This project was created for learning and portfolio purposes to demonstrate Power BI dashboard development and data analysis skills.
