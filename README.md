# Online Retail II - Excel Sales Dashboard

An interactive Excel dashboard analyzing UK-based online retail sales for **2009 and 2010**, built with Pivot Tables, Charts and Slicers.

## Project Overview
This project analyzes transaction data from a UK-based online retailer that sells gift-ware, mostly to wholesalers. The goal is to clean the raw data and turn it into a dashboard that shows revenue trends, top products and top-performing countries.

## Dataset
- **Source:** [[Online Retail II - UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
- **Period used:** 2009 and 2010 only
- **Total rows:** 539,992
- **Key columns:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country

## Tools Used
- Microsoft Excel (Pivot Tables, Pivot Charts, Slicers, Formulas)
- Data cleaning with Excel functions / Power Query

## Data Cleaning Steps
- Removed duplicate records
- Handled missing Customer IDs and blank descriptions
- Separated cancelled orders (invoices starting with "C") and negative quantities
- Created a **Revenue** column (Quantity x Price)
- Extracted Year and Month from InvoiceDate for time-based analysis

## Dashboard Features
- KPI cards: Total Revenue, Total Orders, Total Customers, Average Order Value
- Monthly revenue trend (2009 vs 2010)
- Top 10 products by revenue
- Top countries by revenue
- Interactive slicers: Year, Country, Month

## Key Insights
1. Total sales were £10.29M from 26,461 orders and 4,412 customers, with sales rising strongly from September onwards.
2. The United Kingdom contributed 86% of total sales.
3. Regency Cakestand 3 Tier was the top product by sales, while White Hanging Heart T-Light Holder led by quantity (61,074 units).
4. Registered customers generated 87% of sales and guests 13%.
5. Sales were highest on Thursdays and around midday.

## Dashboard Preview
<img width="1118" height="741" alt="WhatsApp Image 2026-12-18 at 12 39 53 PM" src="https://github.com/user-attachments/assets/86f67a43-f778-40b7-a99d-76990881af86" />


## Files in this Repository
- `images/` - Dashboard screenshots
- `[Your_File_Name].xlsx` - Excel dashboard file (if size allows)
- Full Excel file: [Google Drive link](PASTE_YOUR_LINK_HERE)

## How to Use
1. Download the Excel file from the Drive link above.
2. Open it in Microsoft Excel.
3. Use the slicers to filter by year, country or month.

## Author
**[Your Name]**
B.Tech, Petroleum Engineering, IIT (ISM) Dhanbad
[LinkedIn link] | [Email]
