# 🛒 ShopSphere E-Commerce Performance Dashboard

An end-to-end interactive **Microsoft Power BI** dashboard built to analyze e-commerce sales, profitability, order volume, and customer purchasing trends across Indian states, product categories, and payment modes.

---

## 📸 Dashboard Preview

<img width="593" height="338" alt="shopsphere_dashboard png" src="https://github.com/user-attachments/assets/8d0c9a99-d7eb-4609-85cc-c54bfc2817db" />


---

## 🎯 Project Objectives
- Analyze multi-category e-commerce orders and revenue performance to uncover actionable business insights.
- Clean, transform, and model raw transactional data (`Orders` and `Order Details`) into an optimized **Star Schema**.
- Build interactive KPI cards, trend charts, and dynamic filters to support executive decision-making.

---

## 🛠️ Tools & Techniques Used
- **Microsoft Power BI Desktop:** Report canvas design, custom dark theme, KPI cards, bar/column/donut charts
- **Power Query (ETL):** Data cleaning, null/duplicate handling, column formatting, and table preparation
- **Data Modeling:** Star Schema relationship linking `Orders` and `Order Details` via `Order ID`
- **DAX:** Custom calculated columns and KPI measures (`Total Sales`, `Total Profit`, `Total Quantity`, `Avg Order Value`)
- **Interactive Filtering:** Quarter (`Qtr 1–Qtr 4`) and `State` slicers with cross-filtering across all visuals

---

## 📊 Dashboard Components
- **KPI Summary Cards:** Total Sales, Total Profit, Total Quantity, and Average Order Value (AOV)
- **Sales by State:** Horizontal bar chart comparing top-performing states
- **Top Customers by Sales:** Column chart highlighting highest-spending customers
- **Profit by Month:** Positive/negative monthly profit trend highlighting profitable peaks and loss-making months
- **Quantity by Payment Mode & Category:** Donut charts showing payment preference and category volume splits
- **Profit by Sub-Category:** Breakdown of top profit-generating sub-categories

---

## 🔍 Key Insights
- **Regional Leaders:** Identifies top revenue-contributing states such as Maharashtra and Madhya Pradesh.
- **Category & Sub-Category Performance:** Highlights the highest-volume product categories (led by Clothing) and most profitable sub-categories (led by Printers and Bookcases).
- **Payment Preferences:** Compares customer usage across Cash on Delivery, UPI, Debit Card, Credit Card, and EMI.
- **Seasonal Profit Trends:** Tracks monthly profit fluctuations across the year, spotlighting both peak sales periods and net-loss months.

---

## 💡 Project Learnings
- Built an interactive **Power BI dashboard** to track and analyze e-commerce sales, profit, order quantity, and customer trends.
- Cleaned and transformed raw datasets in **Power Query** and connected relational tables through **Star Schema** modeling.
- Created custom **DAX calculations** and formatted KPI cards for dynamic metric tracking.
- Implemented interactive **filters and slicers** (`Quarter` and `State`) for dynamic drill-down and cross-filtering.
- Designed customized visualizations including **KPI cards, clustered bar charts, column charts, and donut charts** with a cohesive dark theme.

---

## 📁 Repository Structure
- `ShopSphere_Dashboard.pbix` — Power BI Desktop source file
- `shopsphere_dashboard.png` — Dashboard preview image
- `README.md` — Project documentation

---

## 👩‍💻 Author
**Gauri Ladvikar**  
- 💼 [LinkedIn](https://www.linkedin.com/in/gauri-ladvikar-4a7030291/)  
- 💻 [GitHub](https://github.com/gladvikar)  
- 📩 [gauriladvikar@gmail.com](mailto:gauriladvikar@gmail.com)
