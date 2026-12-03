# amazon-sales-dashboard-india

# Amazon India Sales Dashboard (Excel)

An Excel business-analytics project that analyses **10,000 Amazon India orders (Jan 2024 – Aug 2026)** to answer three business questions: how the business is performing, which products and categories drive it, and where revenue is being lost.

## Tools Used
- Microsoft Excel
- PivotTables and PivotCharts
- Formulas (SUMIFS, COUNTIFS)

## Dataset
`Amazon Sales Data India.xlsx` has 10,000 order records covering order date, product, category, quantity, sales, profit and order status.

## Business Questions and Key Findings

### 1. How is the business performing overall?

| KPI | Value |
|---|---|
| Total Sales | ₹15.58 crore |
| Total Profit | ₹3.32 crore |
| Total Orders | 10,000 |
| Total Units Sold | 24,926 |
| Average Order Value | ₹15,579 |
| Profit Margin | 21% |

- Monthly sales average about ₹48.7 lakh and stay fairly flat through 2024 and 2025.
- Sales in Jan–Aug 2026 are about 7.5% higher than in Jan–Aug 2025.
- July is a peak month every year. July 2026 is the best month, with ₹64.4 lakh in sales.
- February is consistently the weakest month.
- Profit margin stays between 19% and 23% every month, and profit moves in line with sales.

### 2. Which products and categories drive the business?
- **Electronics & Mobiles** generates about **79%** of total sales and profit.
- The **top 5 products are all Electronics**: Laptop Backpack, Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds and Smartwatch.
- Ranks 6–10 are all Home & Kitchen and sell far less (₹30–39 lakh each).
- Apparel & Fashion sells more units than Home & Kitchen but earns about half the sales, because its items are cheaper.
- Profit margin is about 21% in every category, so profit rankings follow sales rankings.

### 3. Order status and revenue loss

| Status | Orders |
|---|---|
| Delivered | 8,147 |
| Shipped | 868 |
| Returned | 485 |
| Cancelled | 500 |

- **Return rate: 4.85%** | **Cancellation rate: 5.00%**
- About **₹1.56 crore (10% of sales)** is lost to returns and cancellations.
- Electronics has the highest return rate (5.39%) and accounts for most of the lost value.
- Apparel has the highest cancellation rate (5.74%).
- Returned and cancelled orders show zero profit but are still counted in Total Sales. Excluding them, net sales are about ₹14.0 crore.

## Dashboard Preview
![Dashboard](<img width="1183" height="778" alt="image" src="https://github.com/user-attachments/assets/103d2c4a-593e-4bd9-81d5-a6e003a76503" />
)

## Recommendations
- **Reduce dependence on Electronics** by growing Home & Kitchen and other categories.
- **Investigate Electronics returns** (quality, descriptions, packaging) because each return is high-value.
- **Reduce cancellations in Apparel and Beauty**, for example with clearer sizing and delivery estimates.
- **Plan inventory and promotions** around the July peak and the February dip.

## How to Use
1. Download `Amazon Sales Data India.xlsx`.
2. Open it in Excel and create PivotTables from the data (Insert → PivotTable).
3. Rebuild the charts and KPI cards using the steps in the analysis above.

## Author
**Shriyanka** – Aspiring Business Analyst
