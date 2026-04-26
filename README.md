# 📊 Sales MIS Dashboard — FMCG Monthly Performance Report

### Built for: SwadIndia Foods Pvt. Ltd. (Fictional FMCG Company)
### Tools Used: Microsoft Excel | Power BI Desktop
### Domain: Sales Analytics | MIS Reporting | Business Intelligence

---

## 🧭 Project Overview

This project simulates a real-world **MIS (Management Information System) Report** of the kind used by Sales Managers at FMCG companies like HUL, Britannia, and ITC.

Every Monday morning, a Sales Manager needs to answer three questions:
- Are we hitting our revenue targets?
- Which regions and salespeople are performing?
- Which product categories are driving growth?

This project builds the system that answers those questions — both as a **formatted Excel MIS Report** and as an **interactive Power BI Dashboard**.

---

## 📁 Dataset

Simulated sales transaction data for 2024 — created entirely in Excel without Python.

| Parameter | Details |
|---|---|
| Company | SwadIndia Foods Pvt. Ltd. |
| Period | January – December 2024 |
| Rows | ~2,500 transactions |
| Salespeople | 20 across 5 regions |
| Products | 15 SKUs across 3 categories |
| Regions | North, South, East, West, Central |
| Categories | Snacks, Beverages, Packaged Foods |

**Columns:** Transaction_ID, Date, Month, Salesperson, Region, Product, Category, Unit Price, Units Sold, Revenue, Monthly Target, Achievement %

---

## 📊 Deliverable 1 — Excel MIS Report

A professionally formatted Excel workbook with 4 sheets:

### Masters Sheet
Reference lookup tables — Salesperson master, Product master with real Indian retail prices, Monthly targets by region reflecting India's festive season pattern (Oct–Dec targets 20% higher).

### Raw Data Sheet
2,500 rows of sales transactions generated using Excel formulas — RANDBETWEEN, VLOOKUP, INDEX-MATCH, TEXT functions.

### Pivot Analysis Sheet
4 Pivot Tables:
- Monthly Revenue summary
- Region-wise Revenue
- Category-wise Revenue
- Salesperson Leaderboard (sorted by revenue)

### Dashboard Sheet
- **KPI Cards:** Total Revenue | Total Target | Achievement % | Best Month
- **Charts:** Monthly trend line | Region bar chart | Category donut chart | Top 5 Salespeople bar chart
- **Slicers:** Month | Region (interactive filters)
- **Design:** Dark grey + blue theme, no gridlines, company header — formatted like a real business document

---

## 📈 Deliverable 2 — Power BI Dashboard

3-page interactive dashboard connected live to the Excel dataset.

### Page 1 — Executive Overview
- Total Revenue KPI card
- Total Target KPI card
- Achievement % (DAX measure using SUMMARIZE to avoid target duplication)
- Monthly Revenue trend line
- Month and Region slicers (tile style)

### Page 2 — Regional & Salesperson Performance
- Revenue by Region bar chart
- Salesperson leaderboard table
- Top and Bottom performer cards
- Month and Region slicers

### Page 3 — Product Analysis
- Revenue by Category donut chart
- Revenue by Product bar chart
- Monthly Revenue trend by Category (3-line chart)
- Region, Month, Category slicers

**Design System:** Dark navy (#0F1117) canvas, electric cyan (#00B4D8) accents, Segoe UI typography, rounded card borders — consistent across all 3 pages.

---

## 💡 Key Business Insights

- **West region** consistently led revenue across all 12 months
- **Packaged Foods** contributed the highest category revenue (~54%)
- Revenue showed a declining trend in H2 2024 — indicating potential target recalibration needed
- Achievement % of ~29% against annual target signals aggressive target-setting typical in FMCG

---

## 🛠️ Skills Demonstrated

- Data simulation and structuring in Excel (RANDBETWEEN, VLOOKUP, TEXT, IFERROR)
- Pivot Tables, Pivot Charts, Slicers
- Professional dashboard formatting in Excel
- Power BI data connection from Excel
- DAX measures (DIVIDE, SUMX, SUMMARIZE, TOPN, SWITCH)
- Multi-page Power BI report design
- MIS report structure and business context understanding

---

## 📂 Files in This Repository

| File | Description |
|---|---|
| `SwadIndia_Sales_MIS_2024.xlsx` | Excel workbook with all 4 sheets |
| `SwadIndia_Sales_MIS_2024.pbix` | Power BI dashboard file |
| `/screenshots` | Dashboard screenshots |

---

## 🖼️ Dashboard Screenshots

### Excel Dashboard
![Excel Dashboard](screenshots/excel_dashboard.png)

### Power BI — Executive Overview
![Power BI Page 1](screenshots/powerbi_page1.png)

### Power BI — Regional Performance
![Power BI Page 2](screenshots/powerbi_page2.png)

### Power BI — Product Analysis
![Power BI Page 3](screenshots/powerbi_page3.png)

---

## 👤 About

**Anurag** — Aspiring Data & MIS Analyst based in Indore, India.
Actively seeking Data Analyst, MIS Analyst, and Business Analyst roles.

[LinkedIn](www.linkedin.com/in/anurag-thakur-69743b39a) | [GitHub](https://github.com/anuraagpro-fresh)
