# 📊 Tableau Sales Performance Dashboard 

A comprehensive Tableau dashboard project for visualizing and analyzing sales data of robotics-related products across different customer types, countries, and product categories. This dashboard serves as a powerful business intelligence tool.

---

## 📁 Repository Structure

```
📦tableau-sales-performance-dashboard
 ┣ 📂data
 ┃ ┗ 📄Sales_.xlsx
 ┣ 📂dashboard
 ┃ ┗ 📄Tableau Dashboard Bonus DSAI203.twb
د
```

---

## 📌 Project Overview

- **Tool Used:** Tableau Desktop
- **Data Source:** Sales_.xlsx (Excel format)
- **Dashboard Output:** Interactive Tableau visualization for business performance monitoring
- **Goal:** Provide insights into sales distribution, customer segmentation, product trends, and revenue analytics.

---

## 🧠 Objectives

✅ Create an interactive dashboard using Tableau  
✅ Extract key insights from sales data using visual elements  
✅ Facilitate business decision-making via analytical storytelling  
✅ Present sales metrics segmented by geography, product, and customer types

---

## 🔍 Dataset Description

The dataset used for this project is stored in `Sales_.xlsx`. It includes order-level sales data with the following schema:

| Column Name     | Description                               | Example                        |
|-----------------|-------------------------------------------|--------------------------------|
| `OrderNum`      | Unique identifier for each order          | 1100934                        |
| `OrderDate`     | Date when the order was placed            | 2017-09-01                     |
| `OrderType`     | Retail or Wholesale                       | Retail                         |
| `CustomerType`  | Business or Individual                    | Business                       |
| `CustName`      | Customer name                             | Gusikowski Group               |
| `CustCountry`   | Country of the customer                   | Morocco                        |
| `CustCity`      | City of the customer                      | Jindayris                      |
| `ProdCategory`  | Category of the product sold              | Drone Kits, Blueprints, eBooks |
| `ProdNumber`    | Product SKU                               | DK204                          |
| `ProdName`      | Full product name                         | BYOD-300                       |
| `Quantity`      | Number of items sold                      | 10                             |
| `Price`         | Price per unit                            | 8.99                           |
| `Discount`      | Discount amount per item                  | 1.798                          |
| `Total Cost`    | Final cost after discount                 | 88.102                         |

---

## 📈 Dashboard Features

The dashboard was designed with business usability in mind, providing the following interactive components:

| Feature                        | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **Date Filters**              | Select specific time ranges for dynamic trend analysis                     |
| **Sales by Country**          | Map visualization of total sales by customer country                       |
| **Revenue by Category**       | Bar charts comparing sales performance across product categories           |
| **Customer Type Breakdown**   | Pie chart showing revenue contribution by Business vs. Individual clients  |
| **Discount Impact Analysis**  | Scatter plots and heatmaps comparing discount levels to revenue outcomes   |
| **Top-Selling Products**      | Ranked list of products with highest total sales                           |
| **Interactive Tooltips**      | Hover to view detailed stats at country or product level                   |
| **Product Category Filters**  | Quickly switch between Robotics Kits, eBooks, Training Videos, etc.       |

---

## 🚀 Getting Started

To run and explore the dashboard locally:

### 🔧 Requirements
- Tableau Desktop 2020.4 or later
- Microsoft Excel (for local viewing of dataset)

### 📥 Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/tableau-sales-performance-dashboard.git
   cd tableau-sales-performance-dashboard
   ```

2. **Open Tableau Workbook**
   - Navigate to `dashboard/Tableau Dashboard Bonus DSAI203.twb`
   - Open using Tableau Desktop

3. **Connect Dataset**
   - Ensure `Sales_.xlsx` is placed in the same directory or update the data source in Tableau:
     - Go to `Data` → `Edit Connection` → Select `Sales_.xlsx`

4. **Explore the Dashboard**
   - Use filters and interactive widgets to drill into KPIs, trends, and business metrics.

---

## 🛠 Tools and Technologies Used

| Tool        | Purpose                                      |
|-------------|----------------------------------------------|
| **Tableau** | Data visualization and interactive dashboards |
| **Excel**   | Raw data manipulation and storage             |
| **GitHub**  | Version control and project sharing           |

---

## 🎓 Academic Context

This project was completed as a bonus submission for the course **DSAI203: Data Visualization and Integration**. The aim was to apply BI and visualization skills in a real-world simulation using Tableau as the primary dashboarding tool.

---

## 📈 Insights Derived

Here are some key insights generated through the dashboard:

1. **Top Countries:** Morocco and Saudi Arabia generated the highest sales.
2. **Product Leaders:** Drone Kits and Robotics Kits are the most in-demand.
3. **Customer Segmentation:** Business customers contributed to ~65% of overall revenue.
4. **Discount Trends:** Discounts were more commonly applied to high-volume wholesale orders.

---

## ✅ KPIs Monitored

- **Total Revenue (Σ Total Cost)**
- **Average Order Value**
- **Units Sold**
- **Revenue by Country/Product/Customer Type**
- **Discount to Revenue Correlation**

