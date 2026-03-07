# 🌍 Global Superstore Sales Dashboard — Tableau Project

> An interactive global sales dashboard built using Tableau Desktop as part of my Data Analytics training at Global Quest Technologies.

---

## 📁 Dataset Overview

| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date of order placed |
| Ship Date | Date of shipment |
| Ship Mode | Shipping method |
| Customer Name | Name of customer |
| Segment | Consumer / Corporate / Home Office |
| Country | Country of order |
| Region | Geographic region |
| Category | Product category |
| Sub-Category | Product sub-category |
| Product Name | Name of product |
| Sales | Revenue generated |
| Quantity | Units ordered |
| Discount | Discount applied |
| Profit | Profit earned |
| Shipping Cost | Cost of shipping |
| Order Priority | Critical / High / Medium / Low |

Key Facts:
- 📦 51,290 total orders
- 🌍 147 countries
- 🗓️ Years: 2011 – 2014
- 🛍️ 3 Categories: Technology, Furniture, Office Supplies
- 👥 3 Segments: Consumer, Corporate, Home Office
- 🌐 13 Regions globally

---

## 🛠️ Tools & Technologies

- **Tableau Desktop** — Dashboard creation and visualization
- **CSV** — Source data format

---

## 📐 Calculated Fields Created

Profit Margin = SUM([Profit]) / SUM([Sales])

Total Orders = COUNTD([Order ID])

Avg Order Value = SUM([Sales]) / COUNTD([Order ID])

Loss Flag = IF [Profit] < 0 THEN "Loss" ELSE "Profit" END

---

## 📈 Dashboard Visuals

| Sheet | Visual Type | Fields Used |
|---|---|---|
| Sheet 1 | KPI Cards (Text Table) | Sales, Profit, Total Orders, Profit Margin |
| Sheet 2 | World Map | Country × Sales (Color) |
| Sheet 3 | Dual Axis Line + Bar | Order Date (Year) × Sales + Profit |
| Sheet 4 | Horizontal Bar Chart | Sub-Category × Sales (Profit as Color) |
| Sheet 5 | Horizontal Bar Chart | Country × Profit (Top 10 Filter) |
| Sheet 6 | Pie Chart | Segment × Sales % |

---

## 🔍 Key Findings

- 📌 Total Revenue: $12.64M with overall Profit Margin of 12%
- 📌 United States leads all countries with highest profit ($286K+)
- 📌 Consumer segment dominates at 51.48% of total sales
- 📌 Phones and Copiers are top performing sub-categories
- 📌 Sales grew consistently — $2.25M (2011) to $4.29M (2014)
- 📌 Tables sub-category runs at a loss — flagged in red on dashboard
- 📌 Spain and El Salvador show negative profits — loss markets

---

## 🎨 Dashboard Features

- Interactive World Map — click any country to filter all visuals
- Red-Green color coding — instantly spot profit vs loss
- Dual axis chart — Sales trend + Profit bars in one visual
- Top N filter — showing only Top 10 countries by profit
- KPI cards — key metrics visible at a glance

---

## 📂 Repository Structure

Global-Superstore-Tableau-Dashboard
 ┣ Global_Superstore_Dashboard.twbx    ← Tableau workbook file
 ┣ data/
 ┃ ┗ Global_Superstore2.csv            ← Source dataset
 ┗ README.md                           ← You are here

---

## 🚀 How to Open

1. Download and install Tableau Desktop or Tableau Public (free)
2. Open Global_Superstore_Dashboard.twbx
3. Dataset is embedded — no additional setup needed
4. Use the interactive filters on the dashboard to explore

---

## 📊 Related Projects

- Mini Project 1 — Amazon Best Sellers Dashboard (Power BI)
- Mini Project 2 — Baskin Robbins Sales Dashboard (Power BI)
- Mini Project 3 — Netflix Content Dashboard (Power BI)
- Tableau Project — Global Superstore Sales Dashboard (Tableau) ← You are here

  📄 Project Report: See Tableau_Superstore_Report.pdf
