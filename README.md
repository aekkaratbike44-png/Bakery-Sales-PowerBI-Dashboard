# Bakery Sales & Performance Dashboard (Power BI)

An interactive business intelligence dashboard analyzing 19,321 bakery sales transactions across multiple branches from 2023 to 2024. Built with Power BI and DAX to track core financial KPIs, customer payment preferences, top-performing products, and operational peak hours to support sales planning and staff scheduling.

---

## Dashboard Preview

![Bakery Sales Dashboard Preview](dashboard_preview.png)

---

## Project Objectives

- **Financial & Operational Tracking:** Monitor Total Revenue, Total Profit, Total Orders, and Average Customer Rating dynamically across years and store branches.
- **Customer & Product Insights:** Identify top-selling products and preferred payment methods to optimize inventory and checkout experience.
- **Operational Optimization:** Pinpoint peak transaction hours to improve staff shift scheduling and baking batch preparation.

---

## Key Metrics & Findings (2023–2024)

- **Total Revenue:** 2.69M
- **Total Profit:** 1.14M (~42.4% profit margin)
- **Total Orders:** 6,576 orders
- **Average Customer Rating:** 3.83 / 5.00
- **Peak Operating Hours:** Two distinct daily rush periods occur in the morning (08:00–10:00, peaking at 09:00) and late afternoon (16:00–17:00), providing clear guidance for front-of-house staffing and fresh batch restocking.
- **Payment Preferences:** Digital payments (UPI at 36.84%) lead transaction volume, followed by Cash (24.54%), Card (21.79%), and Wallet (16.83%).
- **Top Products:** Nankhatai, Paav, and Puff consistently drive the highest unit sales across branches (ST01, ST02, ST03).

---

## Tools & Techniques Used

- **Power BI Desktop:** Data modeling, interactive visualizations, Top N filtering, and custom UI/UX layout design.
- **DAX (Data Analysis Expressions):** Created custom measures for dynamic aggregation and KPI tracking:

```dax
Total Revenue = SUM(Sheet1[Total_Bill])
Total Profit = SUM(Sheet1[Profit])
Total Orders = DISTINCTCOUNT(Sheet1[Order_ID])
Avg Rating = AVERAGE(Sheet1[Customer_Rating])
```

- **Interactive Slicers:** Configured cross-filtering by Year (2023, 2024) and Store ID (ST01, ST02, ST03).

---

## Data Source

- **Dataset:** Historical Bakery Sales Dataset on Kaggle (19,321 transaction records covering 2023–2024 across three store branches).
- **Kaggle URL:** https://www.kaggle.com/datasets/sdcloud/historical-bakery-sales-dataset/data
- **Scope:** The raw dataset was well-structured, allowing the project to focus on KPI modeling, DAX calculations, visual hierarchy, and operational insight extraction.

---

## Repository Structure

- `bakery_dashboard.pbix` — Complete Power BI Desktop report file.
- `bakery_sales_dataset.csv` — Source dataset containing 19,321 transaction records (2023–2024).
- `dashboard_preview.png` — High-resolution screenshot of the dashboard overview.
- `README.md` — Project documentation and key analytical insights.
