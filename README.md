# Online Sales Dashboard – Tableau

## 📌 Objective
Design and build an **interactive business dashboard** in Tableau to help stakeholders monitor sales, profit, customer trends, and operational KPIs.  
The focus is on **usability, interactivity, visual clarity, and storytelling with data**.

---

## 🗂 Dataset
- **Source:** `online_sales_dataset.csv` (from Kaggle)  
- **Key Fields:** InvoiceNo, InvoiceDate, CustomerID, Country, Product Category, Quantity, UnitPrice, Discount, ShippingCost, SalesChannel, PaymentMethod, ReturnStatus, ShipmentProvider  

---

## 🔑 Key Features Implemented
- **KPIs (cards):**
  - Total Net Sales
  - Profit & Profit Margin
  - YoY Growth %
  - Customer Count & Retention Rate
  - Average Order Value (AOV)
- **Trend Analysis:**
  - Monthly Sales trend with YoY comparison
  - Running Total of Sales
- **Breakdowns:**
  - Sales by Product Category
  - Sales by Region/Country (map view)
  - Payment Method share (donut chart)
  - Returns and Shipment Provider performance


---

## ⚙️ Calculated Fields
Some examples of custom calculations:
- **Net Sales** = `[Quantity] * [UnitPrice] - IFNULL([Discount],0) + IFNULL([ShippingCost],0)`
- **Profit** = `[Net Sales] - [Estimated Cost]`  
- **Profit Margin** = `(SUM([Net Sales]) - SUM([Estimated Cost])) / SUM([Net Sales])`  
- **Customer Retention Rate** = Returning Customers ÷ Total Customers  

Also added:
- **Year, Month** extracts for trend charts  
- **YoY %** using `LOOKUP()` table calculation  

---

## 🎛 Parameters
- **Cost % of Sales** (Float, 0.0–1.0, step 0.01, default 0.60) → Used to estimate cost dynamically
- **Top N** → Lets users filter Top Categories by sales  

---

## 🎨 Dashboard Design Choices
- **Layout:**  
  - Top row: KPI cards  
  - Center: Sales Trend + Category/Region analysis  
  - Right: Map & Payment breakdown  
  

- **Filters / Slicers:** Region, Product Category, Sales Channel, Payment Method, Date Range  
- **Interactivity:**  
  - Click on Country or Category to filter all visuals  
  - Dynamic titles (e.g., Sales Trend 2022–2024)  
  - Tooltips with AOV, Return Rate, etc.  

---

## 📂 Deliverable
- **File:** `Task_5_DA.twbx` (Tableau Packaged Workbook including dataset)  
- **README.md** (this file)  

---

## 🚀 How to Use
1. Open `Task_5_DA.twbx` in Tableau Public/Desktop.  
2. Use slicers (Region, Product Category, Date) to filter results.  
3. Adjust **Cost % of Sales** parameter to see impact on profit.  
4. Explore interactive tooltips and drill-down tables.  

---

## ✨ Insights Possible
- Identify top-performing product categories and regions  
- Track sales growth and profitability trends over time  
- Monitor customer retention and order patterns  
- Detect high-return categories or weak shipment providers  
