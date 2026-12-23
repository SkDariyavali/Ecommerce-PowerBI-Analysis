# E-Commerce Data Analysis using Power BI

## Project Overview

This project presents an interactive Power BI dashboard developed using the Olist Brazilian E-Commerce dataset to analyze sales performance, customer behavior, product performance, delivery efficiency, and payment trends from 2016 to 2018.

## Project Objectives

- Analyze overall e-commerce business performance.
- Identify revenue trends and top-performing product categories.
- Understand customer purchasing behavior and retention.
- Evaluate delivery performance and logistics efficiency.
- Analyze payment methods and installment preferences.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Data Visualization
- Microsoft Excel
- MySQL (KPI validation)

## Dataset

Brazilian E-Commerce Public Dataset by Olist.

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The dataset consists of nine CSV files covering orders, customers, products, sellers, payments, reviews, geolocation, order items, and product category translations.

## Data Cleaning and Transformation

- Handled missing values and duplicate records.
- Standardized column names and data types.
- Transformed date and timestamp columns.
- Cleaned geographical coordinates.
- Standardized ZIP codes.
- Merged product category translations.
- Created a dedicated calendar table.

## Data Modeling

- Established relationships between business tables.
- Created one-to-many and one-to-one relationships.
- Implemented a dedicated date dimension.
- Configured cross-filtering and visual interactions.
- Developed reusable DAX measures for business KPIs.

## DAX Measures

Key measures include:

- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Total Products Sold
- Unique Products Sold
- Delivered Customers
- Repeat Customers
- Repeat Customer Rate
- Average Review Score
- Delivery Rate
- On-Time Delivery Rate
- Late Delivery Rate
- Average Delivery Days
- Total Payment Value
- Credit Card Payment Share
- YTD, QTD and MTD Revenue
- Month-over-Month Revenue Growth

## Dashboard Pages

### 1. Executive Overview

- Total Revenue: R$13.22 Million
- Total Orders: 99,441
- Total Customers: 96,096
- Average Order Value: R$137.04
- Delivery Rate: 97.02%

### 2. Product and Sales Analysis

- Total Products Sold: 110,197
- Unique Products Sold: 32,216
- Total Freight Value: R$2.20 Million
- Monthly Revenue Trends
- Top Product Categories by Revenue and Quantity

### 3. Customer Analysis

- Delivered Customers: 93,358
- Repeat Customers: 2,801
- One-Time Customers: 90,557
- Repeat Customer Rate: 3.00%
- Average Review Score: 4.09 out of 5

### 4. Delivery and Logistics Analysis

- Delivered Orders: 96,478
- Delivery Rate: 97.02%
- On-Time Delivery Rate: 91.89%
- Late Delivery Rate: 8.11%
- Average Delivery Days: 12.56

### 5. Payment Analysis

- Total Payment Value: R$15.42 Million
- Average Payment Value: R$159.85
- Average Installments: 3.50
- Credit Card Payments: R$12.10 Million
- Credit Card Payment Share: 78.46%

## Key Business Insights

- Health and beauty is the highest revenue-generating product category.
- Sao Paulo is the leading state by revenue.
- Only 3% of customers with delivered orders made repeat purchases within the analyzed period.
- More than 91% of evaluated deliveries arrived on time.
- Credit cards account for approximately 78% of the analyzed payment value.
- Customer retention and delivery efficiency represent opportunities for business improvement.

## Dashboard Features

- Five interactive dashboard pages
- 25 KPI cards
- 20 analytical charts
- Dynamic year slicers
- Interactive cross-filtering
- Customer segmentation
- Revenue trend analysis
- Geographic performance analysis
- Payment method analysis

## KPI Definitions

- Revenue represents delivered merchandise sales, excluding freight.
- Average Order Value represents merchandise revenue per delivered order.
- Customer retention metrics are based on delivered orders.
- Average delivery duration excludes missing or invalid delivery timestamps.
- Payment value is a separate metric from merchandise revenue.

## Project Files

- Ecommerce_Power_BI_Analysis.pbix
- Screenshots/
- README.md

## How to Use
1. Download the Power BI project file.
2. Open it using Microsoft Power BI Desktop.
3. Navigate through the five dashboard pages.
4. Use the year slicers and interactive visuals.
5. To refresh the data, download the original dataset and update the local data source paths in Power Query.

## Dashboard Screenshots

### 1. Data Model

![Data Model](Screenshots/01_Data_Model.png)

### 2. Executive Overview

![Executive Overview](Screenshots/02_Executive_Overview.png)

### 3. Product and Sales Analysis

![Product and Sales Analysis](Screenshots/03_Product_Sales_Analysis.png)

### 4. Customer Analysis

![Customer Analysis](Screenshots/04_Customer_Analysis.png)

### 5. Delivery and Logistics Analysis

![Delivery and Logistics Analysis](Screenshots/05_Delivery_Logistics_Analysis.png)

### 6. Payment Analysis

![Payment Analysis](Screenshots/06_Payment_Analysis.png)

## Conclusion

This project demonstrates practical data analysis skills through data cleaning, transformation, relational data modeling, DAX calculations, interactive dashboard development, and business insight generation.

## Author

**Shaik Dariyavali**

Data Analytics Portfolio

### Technical Skills

- Microsoft Excel – Data Cleaning, Pivot Tables, Dashboards
- SQL (MySQL) – Joins, CTEs, Subqueries, Window Functions
- Power BI – Power Query, DAX, Data Modeling, Interactive Dashboards
- Python – NumPy, Pandas (Foundational Skills)
- Data Cleaning and Transformation
- Exploratory Data Analysis (EDA)
- Data Visualization and Business Intelligence
- KPI Analysis and Business Reporting
- Git and GitHub

### GitHub Profile

https://github.com/SkDariyavali