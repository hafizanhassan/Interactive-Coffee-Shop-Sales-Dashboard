# ☕ Interactive Coffee Shop Sales Dashboard (Excel)
Interactive Microsoft Excel dashboard analyzing ~149,000 coffee shop transactions (H1 Jan-June 2023) across three NYC locations using PivotTables, PivotCharts, and dynamic slicers.

##  Coffee Shop Sales Dashboard 

![Dashboard Overview](images/dashboard_overview.png)

## 📌 Project Overview
Acting as a franchise owner for **Maven Roasters** (a New York City coffee chain with locations in Lower Manhattan, Hell's Kitchen, and Astoria), I analyzed **~149,000 transaction records** from the first half of 2023 (Jan–Jun) to uncover sales trends, peak operating hours, and top-performing products.

**Tools Used:** Microsoft Excel (Formulas, PivotTables, PivotCharts, Interactive Slicers)

---

## 🛠️ Data Preparation & Feature Engineering
To prepare the raw transactional data for multi-dimensional analysis, I audited the dataset for missing values or outliers and engineered the following fields:
* **Revenue:** `=transaction_qty * unit_price`
* **Month & Month Name:** `=MONTH(transaction_date)` and `=TEXT(transaction_date, "mmm")`
* **Day of Week & Name:** `=WEEKDAY(transaction_date, 2)` and `=TEXT(transaction_date, "ddd")`
* **Hour of Day:** `=HOUR(transaction_time)`

---

## 📊 Key Findings & Business Insights
* **Steady H1 Revenue Growth:** Total revenue trended upward consistently from January through June 2023 across all locations.
* **Commuter vs. Neighborhood Traffic Patterns:** 
  * **Lower Manhattan** experiences an intense morning commute rush between **7:00 AM and 10:00 AM** (peaking sharply on Mondays) before dropping off steeply after 6:00 PM.
  * **Astoria** maintains steadier foot traffic throughout the afternoon and evening until closing.
* **Product Mix & Location Preferences:** **Coffee** and **Tea** lead overall transaction volume, followed by Bakery items. However, top sellers vary by neighborhood—espresso dominates in Lower Manhattan, while chai tea leads in Astoria.

---

## 💡 Actionable Recommendations
1. **Optimize Operating Hours & Staffing:** In Lower Manhattan, consider closing earlier (around 6:00 PM or 7:00 PM) to cut evening labor costs during low-traffic hours, while reallocating staff to handle the 7:00–10:00 AM rush.
2. **Tailor Inventory by Store Location:** Prioritize espresso bean stock and fast-prep items in Lower Manhattan, while featuring chai tea blends and afternoon bakery bundles in Astoria.

---

## 🔍 Interactive Slicer Views

| Lower Manhattan | Astoria |
| :---: | :---: |
| ![Lower Manhattan](images/dashboard_lower_manhattan.png) | ![Astoria](images/dashboard_astoria.png) |
