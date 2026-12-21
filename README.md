# 📊 Sales Performance & Customer Analytics Dashboard (Power BI)

An interactive, multi-page executive **Power BI** analytics dashboard built on an India-focused retail sales dataset. Designed with a custom **Slate Charcoal (`#2A3F4C`) & Golden Amber (`#CB931B`)** theme, this report transforms raw transactional records into actionable insights across **revenue performance, product profitability, and customer return behavior**.

---

## 🛠️ Tech Stack

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-M%20Language-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis%20Expressions-2A3F4C?style=for-the-badge)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Modeling](https://img.shields.io/badge/Star%20Schema-Data%20Modeling-CB931B?style=for-the-badge)

---

## 📌 Key Features & Architecture

- **Custom Navigation:** Built-in **Page Navigator** buttons (`Dashboard`, `Product Insights`, `Customer & Returns`) styled to match the amber/slate theme for seamless multi-page switching.
- **Global Interactive Slicers:** Dynamic filtering across **Month** (vertical slicer), **Product Category**, **Payment Method**, and **Product Name**.
- **Data Cleaning & Transformation (Power Query):** Removed redundant header rows, standardized data types, created custom weekday columns (`Order_Date`), and structured a clean **Star Schema** model with a dedicated **Custom Calendar** table.
- **Dynamic KPIs & DAX Measures:**
  - `Net Sales` (`72.02M`)
  - `Gross Profit` (`15.26M`) & `Profit Margin %` (`21.19%`)
  - `Avg Discount %` (`20.12%`)
  - `Total Shipping Cost` (`93.85K`)
  - `Highest Selling Product` (`Headphones`)
  - `Total Customers` (`1.48K`), `Total Orders` (`1K`), & `Avg Customer Age` (`35.72`)
  - `Return Rate %` (`15.00%`) & `Total Returned Orders` (`222`)

---

## 📑 Dashboard Pages Breakdown

### 1. Executive Overview (`Dashboard`)
Provides a high-level snapshot of business performance:
- **KPI Cards:** Net Sales, Gross Profit, Average Price, Total Orders, and Return Rate %.
- **Geospatial Analysis:** `Sales by City & Region` map visual across India.
- **Trend & Distribution:** Monthly quantity trends (`Total Quantity by Month`), `Net Sales by Day of Week`, `Transactions by Payment Method` donut chart, and `Orders by Rating Status`.
- **Rankings & Summary:** `Top 5 Products by Net Sales` and a category performance summary matrix.

![Dashboard Overview](Dashboard.png)

### 2. Product & Profitability Insights (`Product Insights`)
Deep dive into product-level margins, discounts, and logistics:
- **KPI Cards:** Net Sales, Profit Margin %, Avg Discount %, Total Shipping Cost, and Highest Selling Product.
- **Discount vs. Profit Scatter Chart:** Identifies high-margin vs. heavily discounted products across categories (`Electronics`, `Furniture`, `Sports`, `Clothing`, etc.) with interactive tooltips.
- **Category Breakdown:** `Gross Profit vs Shipping Cost by Category` and `Bottom 5 Products by Net Sales`.
- **Detailed Product Table:** Net Sales, Gross Profit, and Profit Margin % per product.

![Product Insights](Product_Insights.png)

### 3. Customer & Order Behavior (`Customer & Returns`)
Tracks customer demographics, payment trends, and return drivers:
- **KPI Cards:** Total Customers, Total Orders, Return Rate %, Avg Customer Age, and Total Returned Orders.
- **Order Status Analysis:** Stacked bar & column charts comparing `Delivered`, `Returned`, `Cancelled`, `Pending`, and `Shipped` orders across **Product Categories** and **Payment Methods**.
- **Demographic Split:** `Orders by Gender` donut chart.
- **City-Level Return Risk:** Top cities ranked by `Return Rate %` (filtered with Top N to eliminate scrollbars).

![Customer and Returns](Customer_Returns.png)

---

## 📂 Repository Structure

```text
├── Sales_Dashboard.pbix       # Interactive Power BI Desktop report file
├── Sales_Dashboard.pdf        # Static PDF export (viewable without Power BI)
├── Dashboard.png              # Page 1 Screenshot
├── Product_Insights.png       # Page 2 Screenshot
├── Customer_Returns.png       # Page 3 Screenshot
└── README.md                  # Project documentation
🚀 How to View This Project
Without Power BI Desktop: Open Sales_Dashboard.pdf directly in your browser or preview the screenshots above.
Interactive Experience:
Download Sales_Dashboard.pbix.
Open it using Power BI Desktop (free on Windows).
Use Ctrl + Click on the left-side Page Navigator buttons to switch between pages inside Power BI Desktop.
👨‍💻 Author

Pratick Majhi

GitHub: @Pratick-Script
LinkedIn: Pratick Majhi
