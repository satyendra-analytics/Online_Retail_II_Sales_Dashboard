# Online Retail II - Excel Sales Dashboard

An interactive Excel dashboard analyzing UK-based online retail sales for **2009 and 2010**, built with Pivot Tables, Charts and Slicers.

## Project Overview
This project analyzes transaction data from a UK-based online retailer that sells gift-ware, mostly to wholesalers. The goal is to clean the raw data and turn it into a dashboard that shows revenue trends, top products and top-performing countries.

## Dataset
- **Source:** [Online Retail II - UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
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
1. [Example: Revenue peaked in November, indicating strong seasonal demand]
2. [Example: United Kingdom contributed X% of total revenue]
3. [Example: Top product was ______ with revenue of ______]
4. [Example: Cancelled orders accounted for X% of all invoices]

## Dashboard Preview
![Dashboard](images/dashboard.png)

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
