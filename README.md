# Olist E-Commerce Sales & Delivery Performance Dashboard (2016–2018)

An interactive executive dashboard built in **Microsoft Excel** analyzing **96,470 orders** and **R$ 15.42M in revenue** from the Brazilian E-Commerce Public Dataset by Olist.

![Dashboard Preview](dashboard_preview.png)

---

## Business Objective
To evaluate revenue growth, top-performing product categories, regional order concentration, and the direct impact of delivery delays on customer satisfaction.

---

## Key Metrics (2016–2018)
- **Total Orders:** 96,470
- **Total Revenue:** R$ 15.42M
- **Average Order Value (AOV):** R$ 159.83
- **On-Time Delivery Rate:** 91.89%
- **Average Review Score:** 4.16 / 5

---

## Key Insights
1. **Delivery Delays Drive Severe Rating Drops:** On-time deliveries average a **4.29 / 5** review score, whereas late deliveries plunge to **2.57 / 5**—a **1.72-star drop**. Improving logistics in delayed corridors is the single biggest lever for customer retention.
2. **Heavy Regional Concentration:** **São Paulo (SP)** alone accounts for **40,494 orders (~42% of total volume)**, followed by **Rio de Janeiro (RJ — 12,350)** and **Minas Gerais (MG — 11,354)**.
3. **Top Revenue Drivers:** **Health & Beauty (R$ 1.41M)**, **Watches & Gifts (R$ 1.26M)**, and **Bed, Bath & Table (R$ 1.22M)** lead category revenue.
4. **Strong Growth & Seasonal Peak:** Monthly revenue scaled rapidly through 2017, peaking in **November 2017 (R$ 1.15M)** during Black Friday before stabilizing above R$ 1M/month in 2018.

---

## Tools & Techniques Used
- **Data Cleaning & Preparation:** Python (Pandas in Google Colab) & Microsoft Excel
- **Data Modeling & Analysis:** Excel Pivot Tables, Dynamic KPI Formulas (`COUNTA`, `COUNTIF`, custom number formatting)
- **Interactive Visualization:** Excel PivotCharts, Timeline Slicer (`order_purchase_timestamp`), and multi-chart Slicers (`delivery_status`, `customer_state`)

---

## Repository Structure
- `Olist_Executive_Dashboard.xlsb` — Complete interactive Excel binary workbook (`Data`, `Pivots`, `Sheet3`, and `Dashboard` tabs)
- `Olist_Ecommerce_Sales_Analysis.ipynb` — Python (Pandas) notebook for data cleaning, merging, and exploratory analysis
- `dashboard_preview.png` — High-resolution dashboard snapshot
```[cite: 22]
