# 🥐 Bakery Sales & Performance Dashboard (Power BI)

An interactive business intelligence dashboard analyzing **19,321 bakery sales transactions** across multiple branches from **2023 to 2024**. Built with Power BI and DAX to track core financial KPIs, customer payment preferences, top-performing products, and operational peak hours to support sales planning and staff scheduling.

---

## 📊 Dashboard Preview

![Bakery Sales Dashboard Preview](dashboard_preview.png)
*(Note: Upload your full-screen dashboard screenshot named `dashboard_preview.png` to this repository to display the preview above.)*

---

## 🎯 Project Objectives
* **Financial & Operational Tracking:** Monitor Total Revenue, Total Profit, Total Orders, and Average Customer Rating dynamically across years and store branches.
* **Customer & Product Insights:** Identify top-selling products and preferred payment methods to optimize inventory and checkout experience.
* **Operational Optimization:** Pinpoint peak transaction hours to improve staff shift scheduling and baking batch preparation.

---

## 📈 Key Metrics & Findings (2023–2024)
* **Total Revenue:** 2.69M
* **Total Profit:** 1.14M (~42.4% profit margin)
* **Total Orders:** 6,576 orders
* **Average Customer Rating:** 3.83 / 5.00
* **Peak Operating Hours:** Two distinct daily rush periods occur in the **morning (08:00–10:00, peaking at 09:00)** and **late afternoon (16:00–17:00)**, providing clear guidance for front-of-house staffing and fresh batch restocking.
* **Payment Preferences:** Digital payments (**UPI at 36.84%**) lead transaction volume, followed by Cash (24.54%), Card (21.79%), and Wallet (16.83%).
* **Top Products:** *Nankhatai*, *Paav*, and *Puff* consistently drive the highest unit sales across branches (`ST01`, `ST02`, `ST03`).

---

## 🛠️ Tools & Techniques Used
* **Power BI Desktop:** Data modeling, interactive visualizations, Top N filtering, and custom UI/UX layout design.
* **DAX (Data Analysis Expressions):** Created custom measures for dynamic aggregation and KPI tracking:
  ```dax
  Total Revenue = SUM(Sheet1[Total_Bill])
  Total Profit = SUM(Sheet1[Profit])
  Total Orders = DISTINCTCOUNT(Sheet1[Order_ID])
  Avg Rating = AVERAGE(Sheet1[Customer_Rating])
