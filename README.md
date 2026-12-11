# Amazon India Sales Dashboard

## Project Overview

The Amazon India Sales Dashboard is a Business Analytics project developed using Microsoft Power BI.

The objective is to analyse Amazon India sales data and present important business information through a clear management dashboard, helping decision-makers understand overall sales, profitability, product performance, order status and business operations.

## Dashboard Preview

![Amazon India Sales Dashboard](Screenshots/dashboard-overview.png)

## Business Objectives

The dashboard focuses on four key business areas:

1. **Overall Sales & Profit Performance** – Understand overall sales, profitability and monthly business trends.
2. **Category & Product Performance** – Identify high-performing categories and products.
3. **Order Status & Revenue Loss** – Analyse delivered, shipped, returned and cancelled orders.
4. **Payment, Fulfillment & Geographic Performance** – Compare payment methods, fulfillment methods and state-wise business performance.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Source data |
| Power BI Desktop | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Business calculations and KPIs |
| Git | Version control |
| GitHub | Repository and project documentation |

## Dataset Description

The source dataset contains:

- 10,000 order records
- 13 columns
- Order dates, product categories and product names
- Quantities, unit prices, discounts and sales
- Profit information
- Payment methods and fulfillment methods
- Order statuses and shipping states

The original Excel workbook is not included as a separate file in this repository.

## Key Dashboard Features

### 1. Overall Sales & Profit Performance
- Total Sales
- Total Profit
- Total Orders
- Total Units Sold
- Average Order Value
- Profit Margin
- Monthly Sales & Profit Trend

### 2. Category & Product Performance
- Category-wise Sales
- Category-wise Profit
- Category-wise Units Sold
- Top 10 Products by Sales

### 3. Order Status & Revenue Loss
- Delivered Orders
- Shipped Orders
- Returned Orders
- Cancelled Orders
- Return Rate
- Cancellation Rate
- Category-wise Returns & Cancellations

### 4. Payment, Fulfillment & Geographic Performance
- Sales by Payment Method
- Profit by Payment Method
- Sales by Fulfillment Method
- Profit by Fulfillment Method
- State-wise Sales
- State-wise Profit
- State-wise Orders

## Key Performance Indicators

The dashboard uses DAX measures to calculate important business metrics, including:

- Total Sales
- Total Profit
- Total Orders
- Units Sold
- Average Order Value (AOV)
- Profit Margin
- Return Rate
- Cancellation Rate

## Project Structure

```text
amazon-india-business-analytics/
│
├── Dashboard/
│   └── Amazon Dashboard Project.pbix
│
├── Documentation/
│   └── Business_Analysis.md
│
├── Screenshots/
│   └── dashboard-overview.png
│
├── README.md
└── .gitignore
```

## Data Privacy

The original Excel source workbook is excluded from the repository.

The Power BI project contains an imported data model. Repository access should remain restricted unless permission to share the project data has been obtained.

## Author

**Mohammed Kamran Khan**

Business Analytics Internship Project

Technologies: Excel | Power BI | Power Query | DAX | Git | GitHub
