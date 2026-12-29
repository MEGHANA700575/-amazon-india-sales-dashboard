# Amazon India Sales & Performance Dashboard

## Project Overview

The **Amazon India Sales & Performance Dashboard** is an interactive business intelligence project developed using Microsoft Power BI. It analyses sales, profitability, customer orders, product performance, payment methods, fulfilment methods and geographical trends.

The objective is to transform raw sales data into meaningful business insights through interactive visualisations and KPIs.

## Tools & Technologies

- Microsoft Power BI Desktop
- Google Sheets
- DAX (Data Analysis Expressions)
- Data Visualisation
- Data Cleaning and Analysis

## Dataset Overview

The dataset contains 10,000 sales records covering the period from **January 2024 to August 2026**.

It includes 13 columns:

- Order ID
- Order Date
- Category
- Product
- Quantity
- Unit Price (INR)
- Discount Percentage
- Total Sales (INR)
- Profit (INR)
- Payment Method
- Fulfilment
- Order Status
- Shipping State

## Data Preparation

The following data preparation activities were performed:

- Reviewed the dataset structure and column headings.
- Checked for missing values.
- Checked for duplicate records and Order IDs.
- Prepared the dataset for Power BI analysis.
- Created calculated measures using DAX.

## Key Performance Indicators

| KPI | Calculation |
|---|---|
| Total Sales | Sum of Total Sales |
| Total Profit | Sum of Profit |
| Total Orders | Distinct count of Order IDs |
| Units Sold | Sum of Quantity |
| Average Order Value | Total Sales / Total Orders |
| Profit Margin | Total Profit / Total Sales × 100 |
| Return Rate | Returned Orders / Total Orders × 100 |
| Cancellation Rate | Cancelled Orders / Total Orders × 100 |

## Dashboard Pages

### 1. Sales Overview
- Overall sales and profit KPIs.
- Monthly sales and profit trends.
- Sales by product category.
- Top 10 products by sales.
- Order status distribution.
- Return and cancellation rates.
- Interactive date, category and state filters.

### 2. Operational Performance
- Sales by payment method.
- Sales by fulfilment method.
- State-wise sales performance.
- State-wise profit performance.
- State-wise order distribution.

### 3. Returns & Payment Analysis
- Profit by payment method.
- Profit by fulfilment method.
- Category-wise returns.
- Category-wise cancellations.

## Preliminary Business Insights

The following observations are based on the current dashboard analysis and should be checked against the final visuals:

1. Electronics & Mobiles contributes approximately 79.32% of recorded sales.
2. UPI accounts for approximately 50.4% of recorded sales.
3. Amazon FBA contributes approximately 69% of fulfilment-related sales.
4. Maharashtra represents approximately 19% of recorded sales.

## Business Recommendations

1. **Category strategy:** Monitor the profitability and sales contribution of Electronics & Mobiles while identifying opportunities to improve the performance of other categories.
2. **Payment strategy:** Continue analysing UPI performance and evaluate payment-method trends to improve the customer checkout experience.
3. **Operational strategy:** Monitor return and cancellation patterns across categories to identify areas where fulfilment and product-related improvements may be needed.

## Dashboard Interactivity

Users can explore the dashboard through interactive slicers and filters, including:

- Order date
- Product category
- Shipping state
- Payment method

Selecting a filter dynamically updates the relevant dashboard visuals.
<img width="1492" height="1604" alt="image" src="https://github.com/user-attachments/assets/a0d446c6-d49a-40bf-b96f-5cc5380feb9f" />


## Limitations

- The analysis is based on the records available in the supplied dataset.
- Returned and cancelled orders are identified through their order status.
- Refund and recovery information is not available; therefore, actual net revenue loss cannot be calculated.
- Recorded sales should not automatically be interpreted as realised revenue.

## Project Outcome

The project demonstrates the use of data preparation, DAX calculations, interactive reporting and business intelligence techniques to analyse e-commerce sales performance.

**Developed as part of an internship project.**
