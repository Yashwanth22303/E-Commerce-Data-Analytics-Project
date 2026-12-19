##  E-Commerce Data Analytics Project

# Project Overview

This project focuses on analyzing an Indian e-commerce dataset to
understand sales performance, customer behaviour, product performance,
and order trends.

The project follows an end-to-end data analytics workflow using
Microsoft Excel, MySQL, and Power BI.

The objective is to transform raw business data into meaningful
insights that can support better business decisions.

# Business Problem

E-commerce businesses generate large amounts of data related to
customers, products, sales, and orders.

Without proper analysis, it can be difficult to identify
revenue trends, understand customer behaviour, evaluate
product performance, and monitor order statuses.

This project uses data analytics techniques to explore
these areas and identify opportunities for business improvement.

# Project Objectives

- Analyze overall sales and revenue performance.
- Identify monthly revenue and order trends.
- Evaluate state-wise sales performance.
- Identify top-performing products.
- Understand customer segments and purchasing patterns.
- Analyze order status distribution.
- Develop an interactive Power BI dashboard.
- Generate actionable business insights and recommendations.

# Tools & Technologies Used

  Tools                        Purpose

1.Excel               -        Data cleaning and Pre processing

2.Sql                 -        Data exploration, querying, and business analysis

3.Power Bi            -        Data modelling, DAX calculations, and dashboard creation


# Key Skills Demonstrated

- Data Cleaning and Preprocessing
- SQL Queries and Joins
- Aggregate Functions and Window Functions
- Data Modelling and Relationships
- DAX Measures
- Data Visualization
- Business Analysis and Insights


# Dataset Description

The project uses an Indian E-Commerce Sales Analytics dataset
obtained from Kaggle.

The dataset consists of three main tables:

# 1. Customers
Contains customer-related information such as:
- Customer ID
- Customer Name
- Gender
- Age
- City and State
- Customer Tier
- Registration Date
- Total Orders and Total Spent

# 2. Products
Contains product-related information such as:
- Product ID
- Product Name
- Product Category
- Product Price
- Product Details

# 3. Sales
Contains transaction and order-related information such as:
- Order ID
- Customer ID
- Product ID
- Order Date
- Order Status
- Quantity
- Total Price

The three tables were used together to perform
sales, customer, product, and order analysis.


# Data Cleaning and Preprocessing

Data cleaning was performed using Microsoft Excel and MySQL
to improve data quality and ensure consistency.

# Excel
- Checked datasets for duplicate records.
- Reviewed data formats and inconsistencies.
- Standardized phone number formatting.
- Checked and corrected percentage formatting where required.

# MySQL
- Converted date columns into appropriate DATE formats.
- Standardized order date and time values.
- Corrected column data types.
- Verified table structures and data consistency.
- Established relationships using primary and foreign keys.


# SQL Analysis

MySQL was used to perform data validation, database management,
exploratory data analysis, and business analysis across the
Customers, Products, and Sales tables.

# 1. Database Setup and Data Preparation
- Created and selected the project database.
- Explored database tables and verified row counts.
- Inspected table structures and column data types.
- Converted date and time columns into appropriate formats.
- Modified column data types for consistency.

# 2. Data Integrity and Validation
- Checked duplicate records in Customer_ID, Product_ID, and Order_ID.
- Identified NULL values across all three tables.
- Checked missing primary key values.
- Established primary key and foreign key constraints.
- Validated relationships between customers, products, and sales.
- Identified unmatched customer and product records.

# 3. Overall Business Performance
- Calculated total orders and delivered orders.
- Calculated total revenue from delivered orders.
- Calculated average delivered order value.
- Analyzed the delivered order rate.
- Examined order status distribution.
- Calculated percentage contribution of each order status.

# 4. Sales and Revenue Analysis
- Analyzed monthly and yearly revenue.
- Identified highest-performing months and years.
- Examined day-wise and date-wise revenue.
- Calculated month-over-month revenue growth.
- Used the LAG() window function to compare monthly revenue.

# 5. Product Performance Analysis
- Identified the top 10 revenue-generating products.
- Analyzed revenue by product category and brand.
- Identified the most sold products, categories, and brands.
- Compared average product ratings across products, categories, and brands.

# 6. Customer Analysis
- Identified top 10 customers by spending.
- Identified customers with the highest number of delivered orders.
- Analyzed revenue and order distribution by customer tier.
- Calculated customer-tier revenue contribution.
- Identified top-performing cities and states by orders and revenue.
- Compared one-time and repeat customers.

# 7. Order and Delivery Analysis
- Analyzed monthly order distribution by order status.
- Calculated average delivery time.
- Identified products, categories, and brands with higher average delivery times.

# 8. Payment and Discount Analysis
- Analyzed the most frequently used payment modes.
- Calculated revenue contribution by payment mode.
- Examined coupon usage among delivered orders.
- Analyzed order contribution by coupon code.
- Calculated total discounts and percentage contribution by coupon code.


# SQL Concepts and Techniques Used
- Filtering, sorting, and grouping
- Aggregate functions: SUM(), COUNT(), AVG()
- Conditional logic: CASE WHEN
- Joins: INNER JOIN, LEFT JOIN
- Subqueries
- Common Table Expressions (CTEs)
- Window functions: LAG(), SUM() OVER()
- Date and time functions
- NULL handling: NULLIF()
- Data type conversion and table constraints


# Power BI Dashboard

Power BI was used to build an interactive dashboard to visualize
sales performance, customer insights, product performance,
and order trends.

# Data Modelling
- Imported the cleaned Customers, Products, and Sales datasets.
- Created relationships between the three tables.
- Established one-to-many relationships between Customers and Sales,
  and Products and Sales.

# DAX Measures
Created measures to calculate:
- Delivered Orders
- Total Revenue
- Average Order Value
- Total Customers
- Total Products
- Total Orders

# Dashboard KPIs
- Total Orders
- Total Revenue
- Average Order Value
- Total Customers
- Total Products

# Visualizations
- Monthly Revenue Trend
- Revenue by State
- Top 10 Products by Revenue
- Order Status Distribution
- Revenue by Customer Tier
- Monthly Orders Trend

# Dashboard Features
- Interactive visual filtering.
- Revenue and order trend analysis.
- Customer and product performance analysis.
- Order status distribution analysis.


# Dashboard Preview

![E-Commerce Dashboard](<Dashboard Screenshots/E-Commerce_Dashboard.png>)

## Business Insights

### 1. Sales Performance

- March 2026 recorded the highest monthly revenue at approximately ₹19.91 crore.
- February 2025 recorded the lowest monthly revenue at approximately ₹17.21 crore.
- October was the highest revenue-generating month in 2025,
  contributing approximately ₹19.62 crore.
- Revenue increased significantly from February to March 2026.
- 2025 recorded the highest total revenue at approximately ₹228.33 crore.
- Revenue totals for 2024 and 2026 represent partial-year periods,
  so direct full-year comparisons are not appropriate.
- March 2025 recorded the highest month-over-month revenue growth
  at 13.06%.
- February 2025 experienced the largest month-over-month decline
  of 11.60%.
- Revenue recovered strongly in March 2025, increasing by 13.06%
  compared with February.
- March 2026 also showed strong growth of 8.98% compared
  with February 2026.
- Monthly revenue showed fluctuations throughout the analyzed period.

### 2. Product Performance

**Top Products**
- Noise Watch V1 generated the highest product revenue (₹15.49 crore).
- boAt Headphones V6 recorded the highest quantity sold (2,754 units).

**Product Categories**
- Electronics generated the highest revenue (₹344.33 crore) and sales quantity (66,757 units).
- Home ranked second in revenue, while Fashion ranked second in quantity sold.

**Brand Performance**
- HP generated the highest brand revenue (₹75.49 crore).
- Puma recorded the highest brand sales quantity (16,145 units).
- Noise and boAt also showed strong revenue performance.

### 3. Customer Analysis

**Customer Spending and Orders**
- The highest-spending customer recorded approximately ₹1.09 crore in spending.
- The customer with the highest number of delivered orders placed 430 orders.

**Customer Tier Performance**
- Platinum customers generated the highest revenue of approximately ₹445.54 crore.
- Platinum customers contributed 93.96% of total revenue.
- Gold and Silver customers contributed approximately 4.90% and 1.13% of revenue, respectively.

**Geographical Performance**
- Madurai, Tamil Nadu, recorded the highest revenue at approximately ₹13.60 crore.
- New Delhi ranked second, generating approximately ₹13.37 crore.

**Customer Retention**
- Repeat customers accounted for 96.68% of customers.
- One-time customers accounted for 3.32%, indicating a high proportion of repeat customers.

### 4. Order and Delivery Analysis

**Overall Delivery Performance**
- The average delivery time for delivered orders was 4.50 days.
- Delivery times were relatively consistent across product categories.

**Product Performance**
- NCERT Book V1 recorded the highest average delivery time among the listed products at approximately 5.27 days.
- Mamaearth Facewash V9 followed at approximately 5.24 days.

**Category and Brand Performance**
- Sports recorded the highest average delivery time among categories at approximately 4.52 days.
- Nescafe recorded the highest average delivery time among the listed brands at approximately 4.54 days.

### 5. Payment and Discount Analysis

**Payment Mode Analysis**
- UPI was the most frequently used payment mode, accounting for 51.39% of orders.
- Cash on Delivery (COD) ranked second, contributing 32.82% of orders.
- UPI generated the highest revenue, contributing 53.55% of delivered-order revenue.

**Coupon Usage**
- Approximately 20.06% of orders used coupons, while 79.94% did not.
- SAVE10 was the most frequently used coupon, accounting for 9.98% of orders.
- SAVE10 contributed 96.98% of the revenue generated by coupon-used delivered orders.