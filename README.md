# 🎨 TintTech Corp Limited – SQL & Power BI Business Intelligence Project

## 📌 Project Overview

TintTech Corporation Limited is a fictional paint manufacturing company designed to simulate real-world business operations and analytical scenarios.

This project began as a database design exercise involving multiple business entities such as paints, suppliers, customers, orders, employees, inventory, warehouses, invoices, complaints, discounts, and departments. It later evolved into a comprehensive SQL-based business analysis project focused on revenue performance, customer behavior, product performance, supplier contribution, inventory management, employee costs, and business growth trends.

Using MySQL, I designed a normalized relational database, populated it with realistic business data, and performed exploratory and analytical SQL queries to uncover key business insights. The project concludes with an interactive Power BI dashboard featuring KPIs, drill-through analysis, slicers, and business-focused visualizations to support executive decision-making.

---

## 🚀 Project Highlights

* Designed a relational database with 10 interconnected business tables.
* Built and analyzed a dataset containing 1,551+ business records.
* Applied SQL concepts including Joins, Aggregations, CTEs, Subqueries, CASE Statements, and Window Functions.
* Integrated SQL analysis with Power BI to deliver an end-to-end business intelligence solution.
* Solved business problems across revenue, customers, products, suppliers, inventory, employee costs, and business growth.
* Built a 7-page interactive Power BI dashboard with drill-through pages.
* Implemented KPI cards, slicers, maps, trend analysis, and business storytelling.
* Generated actionable recommendations based on analytical findings.
  
---

## 🎯 Business Objective

The primary objective of this project was to analyze TintTech's operational and financial performance using SQL and answer business questions such as:

* Which states generate the highest revenue?
* Which customers contribute the most revenue?
* What factors are driving revenue loss?
* Which products perform well and which underperform?
* Are cancellations impacting business growth?
* How effective are newly launched products?
* Is inventory aligned with product demand?
* How much does the company spend on employees and departments?
* How has business performance changed over time?

---

## 🔄 Project Workflow

1. Designed the Entity Relationship Diagram (ERD).
2. Created a normalized relational database schema.
3. Generated realistic business datasets.
4. Loaded and managed data using MySQL.
5. Performed exploratory data analysis.
6. Answered business-driven questions using SQL.
7. Identified business risks and opportunities.
8. Generated recommendations for operational improvement.
9. Designed and developed an interactive Power BI dashboard to visualize insights and support business decisions.

---

## 🏗️ Database Design

The database was designed using a normalized relational model consisting of interconnected business entities.

### Core Tables

* Paints
* Suppliers
* Customers
* Orders
* Employees
* Departments

### Business & Operations Tables

* Warehouses
* Inventory
* Invoices
* Discounts
* Complaints

### Database Features

* Primary Keys
* Foreign Keys
* Relational Integrity
* Normalized Structure
* Business-Oriented Schema Design

---

## 📊 Database Scale

| Entity            | Records |
| ----------------- | ------- |
| Customers         | 100     |
| Orders            | 500     |
| Invoices          | 500     |
| Paint Products    | 150     |
| Inventory Records | 200     |
| Employees         | 50      |
| Departments       | 8       |
| Warehouses        | 8       |
| Suppliers         | 15      |
| Complaints        | 20      |

Total Business Records Analyzed: 1,551+

---

## 🗺️ Entity Relationship Diagram

### ER Diagram

<img width="815" height="812" alt="ER-Diagram" src="https://github.com/user-attachments/assets/24cda635-3906-4d11-b4f8-0732f419a088" />

The database was modeled to simulate a real-world paint manufacturing and distribution business, covering product management, customer orders, inventory tracking, supplier management, employee administration, invoicing, discounts, and customer complaints.

### Key Relationships

* Customers place Orders.
* Orders contain Paint products.
* Paints are supplied by Suppliers.
* Inventory tracks stock availability across Warehouses.
* Invoices are generated for customer orders.
* Discounts are applied to eligible orders.
* Customers can raise Complaints.
* Employees belong to Departments.
* Departments manage organizational budgets and resources.

---

## 🧠 SQL Concepts Applied

### Data Definition Language (DDL)

* CREATE DATABASE
* CREATE TABLE
* ALTER TABLE
* Constraints

### Data Manipulation Language (DML)

* INSERT
* UPDATE
* DELETE

### Querying & Analysis

* SELECT
* WHERE
* ORDER BY
* GROUP BY
* HAVING
* DISTINCT

### Aggregations

* COUNT()
* SUM()
* AVG()
* MIN()
* MAX()
* ROUND()

### Joins

* INNER JOIN
* LEFT JOIN
* Multi-table Joins

### Advanced SQL

* Common Table Expressions (CTEs)
* Subqueries
* Correlated Subqueries
* CASE Statements
* Window Functions

---

## 📊 Analytical Modules

### Revenue & Order Analysis

* Revenue Generation Analysis
* Revenue Loss Analysis
* Pending Payments Analysis
* Order Status Analysis

### State Analysis

* Revenue by State
* Cancellation Analysis by State
* Revenue Loss Percentage
* State Ranking

### Customer Analysis

* Customer Revenue Contribution
* Customer Segmentation
* Complaint Analysis
* Customer Distribution Analysis

### Product & Supplier Analysis

* Product Performance
* Product Conversion Analysis
* Supplier Contribution Analysis
* Supplier Cancellation Analysis
* Root Cause Investigation

### Inventory & Demand Analysis

* Inventory Valuation
* Stock Distribution Analysis
* Demand vs Inventory Assessment
* Overstock Detection

### Employee & Department Analysis

* Department Budget Analysis
* Employee Salary Analysis
* Workforce Cost Analysis

### Time-Series Analysis

* Month-over-Month Analysis
* Year-over-Year Analysis
* Revenue Trends
* Cancellation Trends
* Product Launch Performance

---

## 📊 Power BI Dashboard

The analytical findings were transformed into an interactive Power BI dashboard consisting of:

- Executive Analysis
- State Analysis (Drill-through)
- Customer Analysis
- Product Analysis
- Cancellation Analysis
- Detailed Cancellation Investigation (Drill-through)
- Supplier Analysis

### Dashboard Features

- KPI Cards
- Drill-through Navigation
- Interactive Slicers
- Dynamic Tooltips
- Maps
- Trend Analysis
- Business-focused Visualizations

---

## 📷 Dashboard Preview

### Executive Analysis
<img width="970" height="547" alt="Screenshot 2026-07-13 122107" src="https://github.com/user-attachments/assets/1306d6fc-3d79-4231-adce-ee215b72465c" />
### State Drill-Through Analysis
<img width="972" height="551" alt="Screenshot 2026-07-13 122126" src="https://github.com/user-attachments/assets/754c51aa-a59c-4b33-81eb-947bd9b5fa6c" />
### Customer Analysis
<img width="972" height="546" alt="Screenshot 2026-07-13 122539" src="https://github.com/user-attachments/assets/a2c98f8d-e870-4d19-88cd-72c4b5af0254" />
### Cancellation Analysis
<img width="969" height="548" alt="Screenshot 2026-07-13 122556" src="https://github.com/user-attachments/assets/ef62fdf5-18fc-4a4b-9aba-ea8c3f27ec23" />
### Cancellation Investigation Drill-Through
<img width="982" height="545" alt="Screenshot 2026-07-13 122615" src="https://github.com/user-attachments/assets/ca91a6c0-66b0-4a03-ad4d-0188c5cfaf1e" />
### Product Analysis
<img width="974" height="553" alt="Screenshot 2026-07-13 122627" src="https://github.com/user-attachments/assets/9c47c174-3ddf-4049-b05c-10ae4ffd9f6d" />
### Supplier Analysis
<img width="975" height="548" alt="Screenshot 2026-07-13 122638" src="https://github.com/user-attachments/assets/4a12b392-a551-4350-b37a-a87520f87b29" />

🎥 Dashboard Walkthrough: https://youtu.be/zbIVJXTZacM

---

## 🔍 Key Findings

### Revenue & Cancellations

* Significant revenue loss was identified due to cancelled orders.
* Rajasthan recorded a 100% cancellation rate.
* Karnataka recorded a 75% cancellation rate.
* Revenue loss in Karnataka exceeded revenue generated.

### Customer Insights

* Revenue was distributed across multiple customers rather than relying on a small customer base.
* Regular customers contributed a significant portion of revenue.
* No new customers were acquired after 2022.

### Product Insights

* Distemper paints showed the highest cancellation rates.
* Metallic finishes experienced elevated cancellation levels.
* Multiple products recorded a 100% cancellation rate.
* Several products maintained a 100% successful conversion rate.

### Inventory Insights

* Inventory valuation reached approximately ₹63.03 Lakhs.
* Inventory value exceeded realized business revenue.
* Certain categories displayed signs of overstocking relative to demand.

### Employee & Budget Insights

* Total departmental budget allocation reached ₹4.10 Crore.
* Monthly employee salary expenditure totaled approximately ₹24.77 Lakhs.
* Workforce costs represent a substantial operational expense.
* Employee performance tracking data was unavailable.

### Business Growth Insights

* More products were launched in 2025 than previous years.
* Despite increased product launches, successful orders declined.
* 2025 products generated the highest number of cancelled orders.
* Year-over-Year analysis indicated weaker business performance in 2025 compared to 2024.

---

## 💼 Business Impact

The analysis identified:

* High-cancellation states impacting revenue generation.
* Products with consistently poor conversion performance.
* Inventory categories with potential overstock risk.
* New product launches failing to improve overall sales performance.
* Workforce costs representing a significant operational expense.
* Customer acquisition stagnation after 2022.

These findings can help management improve profitability, inventory planning, product strategy, customer retention, and operational efficiency.

---

## 💡 Recommendations

* Capture cancellation reasons during order cancellation.
* Implement refund tracking for cancelled orders.
* Investigate high-cancellation regions such as Rajasthan and Karnataka.
* Review underperforming 2025 product launches.
* Reduce inventory exposure in low-demand categories.
* Restart customer acquisition efforts.
* Link employee activity with orders to enable productivity analysis.
* Store detailed complaint descriptions for root-cause analysis.
* Track employee performance through department-specific KPIs.
* Regularly compare inventory investment against realized revenue.

---

## ⚠️ Dataset Limitations

Several limitations were identified during analysis:

* No cancellation reason data available.
* No refund tracking information available.
* Complaint descriptions were unavailable.
* Employee performance metrics were not tracked.
* Marketing campaign data was unavailable.
* Product return information was unavailable.

These limitations prevented deeper root-cause analysis in several areas.

---

## 📚 Key Learnings

Through this project, I strengthened my ability to:

* Design relational databases.
* Translate business questions into SQL queries.
* Perform exploratory data analysis using SQL.
* Use CTEs and Window Functions.
* Investigate business problems using data.
* Identify data quality limitations.
* Generate business-focused recommendations.
* Built interactive business dashboards using Power BI.
* Designed KPI-driven business reports.
* Applied drill-through analysis for detailed business investigation.

---

## 🛠️ Tools Used

* MySQL
* MySQL Workbench
* Power BI Desktop
* Git
* GitHub

---

## 👨‍💻 Author

Developed as an end-to-end SQL & Power BI Business Intelligence portfolio project by (www.github.com/Rishika057).

---

## ⚠️ Disclaimer

All company names, customer records, supplier records, employee records, business transactions, and operational data used in this project are fictional and created solely for educational and portfolio purposes.

