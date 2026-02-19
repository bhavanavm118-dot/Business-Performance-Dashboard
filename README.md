Sales & Performance Analytics Dashboard
Project Overview

This project presents an end-to-end Business Intelligence solution built using Power BI and Excel. The objective is to analyze sales performance, profitability, returns, and target achievement using a structured star schema data model. The dashboard provides executive-level insights to support data-driven decision-making.

Tools Used

Power BI (Data Modeling & Dashboard Development)

Microsoft Excel (Data Preparation)

Datasets Used

The project uses multiple structured datasets:

Sales Dataset (Fact Table)

OrderID

OrderDate

CustomerID

ProductID

Quantity

SalesAmount

Discount

NetSales

Cost

Profit

Customers Dataset (Dimension)

CustomerID

CustomerName

Segment

Region

Country

SignupDate

Products Dataset (Dimension)

ProductID

ProductName

Category

SubCategory

UnitPrice

Returns Dataset (Dimension)

OrderID

ReturnDate

ReturnReason

Targets Dataset (Monthly Targets)

Year

Month

TargetSales

DateTable (Created in Power BI)

Date

Year

Month

MonthNumber

YearMonth

MonthTable (Created for Target Mapping)

YearMonth

Year

MonthNumber

Data Modeling

A proper Star Schema model was implemented:

Fact Table: Sales

Dimension Tables: Customers, Products, DateTable, Returns

Monthly Bridge Table: MonthTable

Target Table: Targets

Relationships were defined using one-to-many cardinality with single-direction filtering to maintain model performance and accuracy.

Key Measures (DAX)

Total Sales

Total Profit

Profit Margin %

Total Orders

Return Rate %

Total Target

Sales vs Target %

Year-over-Year Growth %

Dashboard Features

The dashboard includes:

KPI Cards for Sales, Profit, Margin, Target Achievement

Monthly Sales vs Target Comparison

Sales Trend Analysis

Profit Trend Analysis

Sales by Category and SubCategory

Sales by Customer Segment

Top 10 Customers

Top 5 Products

Geographic Sales Distribution

Return Rate Analysis

Interactive slicers allow filtering by:

Year

Region

Category

Segment

Business Insights Delivered

Identification of top-performing regions and customer segments

Analysis of profitability across product categories

Evaluation of sales performance against monthly targets

Assessment of return rate impact on revenue

Trend analysis for growth monitoring

Outcome

This project demonstrates:

Strong data modeling skills (Star Schema implementation)

DAX measure creation

KPI-driven dashboard development

Executive-level reporting design

Business performance analysis

How to Use

Open the Power BI file (.pbix).

Use slicers to filter by year, region, or category.

Review KPI cards for performance summary.

Analyze trends and comparisons through charts.# Business-Performance-Dashboard
