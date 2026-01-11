# 📊 Enterprise Sales Analytics & Executive Dashboards  
**Power BI | End-to-End Business Intelligence Project**

---

## 🚀 Project Snapshot (30-Second Overview)

This project presents a **complete end-to-end business intelligence workflow**, starting from raw transactional data and ending with executive-ready dashboards and strategic business recommendations.

- Cleaned and validated raw transactional data in Power Query
- Transformed a single flat table into a structured analytical model
- Built a star-schema–style data model using fact and dimension tables
- Developed core business KPIs using DAX measures
- Designed multi-page Power BI dashboards for executive decision-making
- Translated analytical insights into clear business actions

**Tools:** Power BI (Power Query, Data Modeling, DAX)  
**Focus Areas:** Business analytics, profitability analysis, customer behavior, executive reporting

---

## 🔗 Live Power BI Dashboard

👉 **Interactive dashboard (public view):**  
https://app.powerbi.com/view?r=eyJrIjoiODdmNDcwNDYtZjE0ZS00ZTQ5LWFmMzQtZDRkMGZkNDEyZjlmIiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9

---

## 🧠 Project Story — Why This Project Exists

Sales data is easy to collect, but **decision-ready insight is not**.

Organizations often track revenue without fully understanding:
- Where profit is actually generated
- Which products and customers create long-term value
- Where operational inefficiencies silently erode margins

This project was built to simulate a **real-world BI workflow**, transforming raw sales data into structured insights that support **strategic business decisions**, not just reporting.

---

## 📊 Dataset Description

- **Dataset Type:** Transactional sales data
- **Source Structure:** Single flat transactional table
- **Content Includes:**
  - Orders and revenue
  - Customers and segments
  - Products and categories
  - Geography and shipping modes
  - Time dimensions

The dataset reflects real business complexity, including mixed data types and operational attributes requiring cleaning and modeling before analysis.

---

## 🛠️ End-to-End Project Workflow

### 1️⃣ Data Cleaning & Preparation (Power Query)

Before analysis, the dataset was prepared using Power Query:
- Cleaned column names and standardized formats
- Corrected data types for dates, numeric values, and categorical fields
- Removed inconsistencies and validated key fields
- Ensured analytical readiness for modeling and reporting

This step ensures the dashboards are built on **reliable and accurate data**.

---

### 2️⃣ Data Modeling (From One Table to Analytical Model)

Rather than analyzing a single flat table, the data was transformed into a **structured analytical model**.

The model includes:
- `fact_sales` – transactional sales data
- `dim_calendar` – time intelligence
- `dim_customer` – customer attributes
- `dim_products` – product and category hierarchy
- `dim_geography` – regional information
- `dim_shipmode` – shipping types
- `key_measures` – centralized KPI calculations

This structure improves performance, scalability, and analytical clarity.

---

### 3️⃣ KPI & Measure Development (DAX)

Business KPIs were implemented using DAX, including:
- Total Sales
- Total Profit
- Profit Margin %
- Orders Count
- Customers Count
- Average Order Value (AOV)
- Orders per Customer

Measures were designed to support **comparative analysis, trends, and executive summaries**.

---

### 4️⃣ Power BI Dashboards & Business Narrative

The dashboards follow a **logical decision-making flow**, moving from performance visibility to profitability drivers and strategic actions.

---

## 📈 Dashboards & Business Narrative

### 1️⃣ Sales Performance

This dashboard provides the **executive snapshot** of overall performance.

- **$1.16M total sales** generated across **2,586 orders**
- **409 customers** with an **average order value of $449**
- Overall **profit margin of 11.55%**, indicating moderate profitability

Sales trend analysis shows **steady growth over time**, but profit does not scale proportionally — signaling early **margin pressure**.

Product concentration analysis highlights that:
- A small group of top products drives a disproportionate share of revenue
- Bottom products contribute minimal sales while consuming operational capacity

📸 Screenshot:  
![sales_performance](sales_performance.png)

---

### 2️⃣ Profit Performance Analysis

This page shifts the focus from revenue to **efficiency and profitability quality**.

- **$134K total profit** generated from sales activity
- Profitability varies significantly by **region and category**
- Certain regions achieve strong sales volume while delivering **below-average or negative profit**

Category margin analysis shows:
- **Technology** as the strongest performer with ~**17% margin**
- **Office Supplies** delivering similar margin performance
- **Furniture** significantly underperforming at ~**2–3% margin**

This confirms that **not all revenue is equal**, and margin structure requires strategic attention.

📸 Screenshot:  
![profit performances](profit_performances_analysis.png)

---

### 3️⃣ Customer Analysis

Customer behavior analysis reveals **revenue and profit concentration risk**.

- **793 customers** generate the majority of revenue
- Average **6.32 orders per customer**
- **AOV of ~$459**, indicating strong purchasing power among repeat buyers

Top customer analysis shows:
- A small subset of customers contributes a disproportionate share of profit
- Long-tail customers add volume but limited profitability

Segment analysis confirms:
- **Consumer segment** dominates both sales and profit
- Corporate and Home Office segments contribute less consistently

This creates a clear case for **targeted retention and loyalty strategies**.

📸 Screenshot:  
![customer analysis](customer_analysis.png)

---

### 4️⃣ Recommendations & Business Actions

This final dashboard translates insights into **direct business decisions**, not generic advice.

#### 📍 Geography
- **Oregon operates at ~\$1K net loss** despite generating sales
- Indicates regional pricing, discounting, or logistics inefficiencies

**Action:**  
Re-evaluate regional pricing and delivery cost structures before scaling volume.

---

#### 🚚 Operations & Shipping
- **Standard Class shipping dominates order volume**
- Lower margin per order compared to faster shipping modes

**Action:**  
Optimize shipping cost structure and incentivize higher-margin delivery options.

---

#### 🖥️ Product & Category Strategy
- **Technology category leads with ~$406K in sales and the highest margin**
- Furniture generates volume but weak profitability

**Action:**  
Prioritize Technology in campaigns and cross-selling; reassess Furniture pricing and cost base.

---

#### 👥 Customer Strategy
- Revenue and profit are highly concentrated among top customers
- Repeat purchasing behavior is strong but uneven

**Action:**  
Introduce loyalty programs and personalized offers to protect high-value customers.

📸 Screenshot:  
![recommendations](recommendation.png)

---

## 📁 Project Structure

enterprise-sales-powerbi/
│
├── sales_performance.png
├── profit_performance.png
├── customer_analysis.png
├── recommendations.png
│
├── IntrnetSales_dashboard.pbix
└── README.md


---

## 🧠 Key Outcomes

- Built a complete end-to-end BI workflow
- Transformed raw transactional data into a structured analytical model
- Developed business-focused KPIs using DAX
- Delivered executive-ready dashboards
- Connected data insights directly to business actions
- Produced a portfolio-level Power BI project

---

## 🚀 Skills Demonstrated

- Power Query (data cleaning & preparation)
- Data modeling (fact & dimension tables)
- DAX measures & KPI development
- Business analytics & profitability analysis
- Power BI dashboard design
- Executive-level data storytelling

---

## 📌 Final Note

This project demonstrates how **real business intelligence work is done** —  
from raw data, to clean models, to insights that support strategic decisions.


