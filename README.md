# 🛍️ Best Buy Sales Power BI Dashboard

## 📊 Project Overview
The **Best Buy Sales Dashboard** is an interactive Power BI project designed to analyze and visualize sales performance across various categories, regions, and customer segments.  
It provides insights into **sales trends, profit margins, shipping performance, and customer purchasing behavior** across the United States.

---

## 🎯 Objectives
- Analyze **sales and profit trends** across different time periods and regions.  
- Track **category-wise and sub-category-wise performance**.  
- Understand **shipping efficiency** and **average delivery times**.  
- Forecast future sales using Power BI’s built-in **time-series forecasting**.  
- Study customer behavior through **segment and payment mode** analysis.

---

## 📈 Key Insights

### 💰 Sales Performance
- **Total Sales:** 1.57M  
- **Total Profit:** 175K  
- **Total Quantity Sold:** 22K  
- **Average Delivery Days:** 4  

### 🏷️ Category Analysis
- **Top Category:** Office Supplies (0.64M)  
- **Other Categories:** Technology (0.47M), Furniture (0.45M)

### 🚚 Shipping & Delivery
- **Standard Class** shipping dominates with **0.91M** in sales, followed by **Second Class (0.31M)**.  
- **Same-Day Delivery** shows the lowest sales (0.10M).

### 📦 Sub-Category Insights
- **Top Sub-Categories:** Phones (0.20M), Chairs (0.18M), Binders (0.17M)

### 🌎 Regional Insights
- **Highest Sales by State:** California (0.34M), New York (0.19M), Texas (0.12M).  
- Eastern and Western regions contribute most to total sales.

### 📅 Time-Based Trends
- **Sales & Profit Growth:** Noticeable peaks in **October, November, and December**, indicating high festive demand.  
- **Forecast:** Predictive analysis projects consistent growth in the next 15 days.

### 💳 Payment & Segment Analysis
- **Payment Mode:** Online (35%), COD (43%), Cards (22%).  
- **Customer Segments:** Consumer (48%), Corporate (33%), Home Office (19%).

---

## 🧮 DAX Formulas Used

```DAX
-- Total Sales
Total Sales = SUM(Sales[Sales])

-- Total Profit
Total Profit = SUM(Sales[Profit])

-- Average Delivery Days
Avg Delivery = AVERAGE(Sales[DeliveryDays])

-- Total Quantity
Total Quantity = SUM(Sales[Quantity])

-- Sales Forecast (Time Intelligence)
Sales Forecast = 
CALCULATE(
    SUM(Sales[Sales]),
    DATESINPERIOD(Sales[OrderDate], MAX(Sales[OrderDate]), -15, DAY)
)



🛠️ Tools & Technologies
Tool / Technology	Purpose
Power BI	Dashboard creation & visualization
Excel / CSV	Data source
DAX	Calculated measures & KPIs
Power Query	Data transformation
Power BI Forecasting	Predictive sales trend analysis
🚀 Outcomes

Built a dynamic, filterable Power BI dashboard for Best Buy.

Provided actionable insights on regional sales, profit trends, and customer segments.

Used AI forecasting to predict short-term sales growth.

Improved business visibility for supply chain and marketing decisions.

📂 Project Files

📁 Best Buy Final.pbit – Power BI Template File

🖼️ Dashboard Screenshots – Included for visualization reference

📝 README.md – Documentation file

🧠 Future Enhancements

Integrate real-time data refresh using Power BI Service.

Include customer lifetime value (CLV) and churn prediction using Python.

Add dynamic drill-through reports for deeper product-level insights.
