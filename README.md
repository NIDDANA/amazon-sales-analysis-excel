# E-Commerce Sales Analysis Dashboard | Microsoft Excel

An interactive Excel dashboard for exploring e-commerce sales performance, profitability, regional results, product-category contribution, payment methods, order status, and sales-target achievement.

> **Portfolio project:** Excel Data Analytics | Business Intelligence | Dashboard Reporting

## Dashboard Preview

![E-Commerce Sales Dashboard](Dashboard.png)

## Pivot Table Analysis

![Pivot Table Analysis](%20Pivot%20Tables.png)

## Business Problem

E-commerce businesses need a clear way to monitor sales, profitability, customer orders, payment preferences, and fulfillment performance. This project organizes sales data into an interactive Excel dashboard so users can explore key measures and compare performance across reporting months and regions.

## Project Objectives

- Monitor sales, profit, order volume, delivery rate, and average order value.
- Compare actual sales with sales targets.
- Explore sales performance by region and product category.
- Understand the sales contribution of different payment methods.
- Review order-status distribution.
- Analyze monthly sales trends.
- Use interactive filters to explore the data.

## Tools and Excel Techniques

- Microsoft Excel (.xlsm workbook)
- Data organization and preparation
- Pivot Tables
- Pivot Charts
- KPI cards
- Slicers for Month and Region
- Interactive dashboard layout and data visualization

## Dashboard Components

| Dashboard element | What it helps analyze |
|---|---|
| KPI cards | Total sales, sales targets, total profit, total orders, delivery rate, and average orders/value |
| Sales by Region | Sales contribution by geographical region |
| Payment Method | Sales grouped by payment method |
| Sales by Category | Sales contribution by product category |
| Monthly Trends | Sales across months |
| Order Status | Cancelled, delivered, and shipped orders |
| Targets vs Actual | Actual sales compared with sales targets |
| Month and Region slicers | Interactive filtering of dashboard views |

## Dataset Overview

The workbook's dataset includes fields across these business areas:

- **Order details:** Order ID, Order Date, Month, Quarter, Year
- **Customer details:** Customer ID, Customer Name, Customer Segment
- **Geography:** Country, State, City, Region
- **Sales channel and device:** Sales Channel, Device Type
- **Product information:** Category, Sub-Category, Product Name, Brand, SKU
- **Fulfillment and payment:** Fulfillment Type, Payment Method, Order Status
- **Sales and finance:** Quantity, Unit Price, Discount %, Discount Amount, Gross Sales, Net Sales, Shipping Cost, COGS, Profit, Profit Margin %
- **Delivery and returns:** Delivery Days, Delivery Status, Return Status, Return Reason
- **Customer feedback and membership:** Customer Rating, Review Count, Prime Member
- **Promotions, targets, and inventory:** Promotion Type, Sales Target, Target Achievement %, Inventory Level, Stock Status

## Sample Dashboard Snapshot

The supplied dashboard screenshot is filtered to **January** and the **North** region. The visible KPI cards show the following values for that selected view:

| KPI | Displayed value |
|---|---:|
| Total Sales | 232K |
| Sales Targets | 246K |
| Total Profit | 82K |
| Total Orders | 20 |
| Delivery Rate | 45% |
| Avg Orders (dashboard label) | 12K |

These are values visible in the filtered screenshot, not confirmed full-dataset totals. The dashboard can be explored using its Month and Region slicers.

## Business Use Cases

1. **Sales monitoring:** Track sales performance and compare actual results with targets.
2. **Regional analysis:** Compare sales across regions to identify differences in performance.
3. **Product/category planning:** Understand which categories contribute to sales.
4. **Payment experience:** Review customer payment-method preferences.
5. **Order operations:** Monitor cancelled, delivered, and shipped orders.
6. **Management reporting:** Present key business measures in one interactive view.

## Repository Contents

| File | Description |
|---|---|
| `E-Commerce-Dataset.xlsm` | Main Excel macro-enabled project workbook |
| `E-Commerce-Dataset(AutoRecovered).xlsm` | Auto-recovered copy currently included in the repository |
| `Dashboard.png` | Dashboard screenshot |
| `Pivot Tables.png` | Pivot Table analysis screenshot |
| `README.md` | Project documentation |

## How to Explore

1. Download `E-Commerce-Dataset.xlsm` from this repository.
2. Open it in Microsoft Excel with macro-enabled workbook support.
3. Enable editing and macros only if you trust the workbook and its source.
4. Open the dashboard and use the Month and Region slicers to interact with the report.
5. Review the Pivot Tables supporting the dashboard visuals.

## Key Learning Outcomes

- Structuring and exploring e-commerce sales data.
- Summarizing business metrics with Pivot Tables.
- Building Pivot Charts and KPI cards.
- Connecting interactive slicers to dashboard analysis.
- Presenting business information through a consolidated Excel dashboard.

## Conclusion

This project demonstrates how Microsoft Excel can turn structured e-commerce sales data into an interactive reporting dashboard. It brings together sales, profit, regional, category, payment, order-status, and target-performance views to support business monitoring and analysis.

---

**Author:** Niddana  
**Project type:** Data Analytics / Excel Dashboard  
**Repository:** [amazon-sales-analysis-excel](https://github.com/NIDDANA/amazon-sales-analysis-excel)
