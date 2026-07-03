# Coffee Sales Analysis Dashboard (Excel)

## Objective
Analyze coffee shop sales data for 2023 to identify sales trends, product performance, customer behavior, and store-wise sales distribution using Excel.

## Tools Used
- Microsoft Excel
- Power Query
- Pivot Tables
- Pivot Charts
- Slicers
- Business Analysis

## Process

### 1. Data Cleaning
- Imported CSV file using Get Data
- Checked null values and errors
- Fixed inconsistent data
- Changed data types

### 2. Data Processing
- Created **Size** column from product_detail (Regular, Large, Small)
- Extracted **Month Name** and **Day Name** from transaction_date
- Extracted **Hour** from transaction_time
- Created **Sales = transaction_qty × unit_price**

### 3. Dashboard Analysis
Built Pivot Tables and Charts for:
- Top 10 Products by Quantity
- Hourly Sales
- Store-wise Sales
- Product Category Distribution
- Product Type Distribution
- Size-wise Sales

Added interactive slicers:
- Month Name
- Day Name

## Key Insights
- Total Quantity Sold: **214,470**
- Total Transactions: **149,116**
- Total Revenue: **698,812**
- Monday had the highest sales among weekdays
- June was the highest-performing month
- Ethiopian coffee was the top-selling product in June
- Brewed Chai Tea performed best on Mondays
- Morning hours had the highest sales
- Coffee category contributed the most sales

## Conclusion
The dashboard revealed strong customer demand during morning hours, especially on Mondays and in June. High-performing products and peak sales periods can help the business improve marketing and inventory planning.

## Dashboard Preview
![Coffee Dashboard](dashboard.png)