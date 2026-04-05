# Supply Chain Control Tower 🚚
 
An interactive business intelligence dashboard built in Tableau Public that tracks end-to-end supply chain operations across Pakistan — from raw order data to actionable logistics insights.
 
![Dashboard Preview](dashboard-screenshot.png)
 
🔗 **[View Live Dashboard](https://public.tableau.com/app/profile/noufil.iqbal/viz/SupplyChainControlTower-Pakistan/SupplyChainControlTower?publish=yes)**
 
---
 
## 📊 Project Overview
 
This project demonstrates a complete BI workflow: data modelling, calculated field engineering, geospatial visualisation, and interactive dashboard design — all connected to a live Google Sheets data source.
 
The dashboard answers 4 key business questions:
- Which carrier is causing the most delivery delays?
- Which product categories are operating below break-even?
- Where are freight costs concentrated geographically?
- How is net profit trending month over month?
 
---
 
## 🗺️ Dashboard Features
 
| Feature | Description |
|---|---|
| KPI Tiles | Total Orders, Avg Delay Days, Total Revenue |
| Carrier Delay Chart | Gradient bar chart showing avg delay by carrier with risk coloring |
| Profit Trend | Line chart by category with break-even and avg profit reference lines |
| Route Map | Geospatial map of Pakistan with city dots sized by freight cost |
| Highlight Actions | Hover any carrier to highlight related data across all charts |
| Filter Actions | Click any city on the map to filter the entire dashboard |
 
---
 
## 🗃️ Data Model
 
Three tables joined on `Order_ID`:
 
```
Orders ──────────── Shipments
  │                     │
  └──────── Costs ───────┘
```
 
| Table | Rows | Key Fields |
|---|---|---|
| Orders.csv | 20 | Order_ID, SKU, Category, Quantity, Unit_Price |
| Shipments.csv | 20 | Carrier, Origin/Dest City, Delay_Days, Freight_Cost |
| Costs.csv | 20 | Fuel_Cost, Revenue, Net_Profit, Month |
 
---
 
## 🧮 Calculated Fields
 
```
Delay Flag         →  IF [Delay_Days] > 0 THEN "Delayed" ELSE "On Time" END
Profit Margin %    →  [Net_Profit] / [Revenue] * 100
Revenue per Order  →  [Quantity] * [Unit_Price]
Fuel Cost Impact   →  [Fuel_Cost] / [Revenue] * 100
```
 
---
 
## 📍 Cities Covered
 
Karachi · Lahore · Islamabad · Peshawar · Quetta · Multan
 
---
 
## 🔍 Key Insights
 
- **M&P** averages **4.5 delay days** — nearly 6x worse than TCS (0.75 days)
- **All 4 product categories** are operating below break-even
- **Karachi routes** carry the highest freight cost burden
- **Grocery** hit the lowest profit point in February (-12K)
 
---
 
## 🛠️ Tech Stack
 
- **Tableau Public** — dashboard design and visualisation
- **Google Sheets** — live data source (auto-refreshes in Tableau)
- **Relational data modelling** — 3-table inner join
 
---
 
## 📁 Repository Structure
 
```
supply-chain-tower/
│
├── Orders.csv
├── Shipments.csv
├── Costs.csv
├── dashboard-screenshot.png
└── README.md
```
 
---
 
## 🚀 How to Use
 
1. Download the CSV files from this repository
2. Upload them to Google Sheets (3 separate tabs)
3. Open Tableau Public → Connect to Google Sheets
4. Join the 3 tables on `Order_ID`
5. Recreate the calculated fields listed above
6. Build the charts and assemble the dashboard
 
---
 
## 👤 Author
 
**Noufil Iqbal**
[LinkedIn](www.linkedin.com/in/noufil-iqbal)
 
---
