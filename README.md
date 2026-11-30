# 📊 Brazilian E-Commerce Sales & Delivery Analytics – Power BI Dashboard

An interactive Power BI dashboard designed to analyze Brazilian e-commerce sales, order performance, customer distribution, payment methods, product categories, and delivery performance. The report provides a consolidated view of important business metrics through interactive visualizations, KPI cards, and date filters.

## 1. Project Overview

The Brazilian E-Commerce Sales & Delivery Analytics Dashboard is a business intelligence project developed using Microsoft Power BI.

The dashboard uses the Brazilian E-Commerce Public Dataset by Olist, downloaded from Kaggle, to explore sales performance, order statuses, payment behavior, product categories, customer locations, and delivery efficiency.

It consists of two report pages:

**Page 1 – Sales & Delivery Overview:** A consolidated view of business KPIs, order status distribution, payment methods, and monthly order trends.

**Page 2 – Product & Sales Analysis:** A detailed view of product category performance, customer state distribution, revenue trends, and late delivery patterns.

## 2. Tech Stack

The dashboard was developed using the following tools and technologies:

- 📊 **Power BI Desktop** – Main platform for dashboard development and data visualization.
- 📂 **Power Query** – Data preparation, transformation, and data type management.
- 🧠 **DAX (Data Analysis Expressions)** – Measures, calculated columns, and KPI calculations.
- 🧩 **Data Modeling** – Relationships between orders, customers, products, sellers, payments, and reviews.
- 📁 **File Formats** – `.pbix` for the Power BI report and `.JPG` for dashboard previews.

## 3. Data Source

The project uses the **Brazilian E-Commerce Public Dataset by Olist**, downloaded from Kaggle.

**Dataset Provider:** Olist
**Platform:** Kaggle
**Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains anonymized e-commerce order information from Brazilian marketplaces, covering the period from 2016 to 2018.

### Dataset Tables Used

- `olist_orders_dataset`
- `olist_order_items_dataset`
- `olist_customers_dataset`
- `olist_order_payments_dataset`
- `olist_order_reviews_dataset`
- `olist_products_dataset`
- `olist_sellers_dataset`
- `product_category_name_translation`

### Business Dimensions Analyzed

- Order ID and Order Status
- Order Purchase Date
- Order Delivery and Estimated Delivery Dates
- Product Categories
- Customer State and Location
- Payment Type and Payment Value
- Product Price and Freight Value
- Delivery Delay and Delivery Performance

**Data Attribution:** The original dataset was provided by Olist and accessed through Kaggle. Credit goes to Olist for making this public dataset available for analytical and learning purposes.

**Dataset License:** CC BY-NC-SA 4.0. Refer to the original Kaggle dataset page for licence terms and attribution requirements.

*Note: The original dataset files are not included in this repository. Users can download them directly from the Kaggle source.*

## 4. Business Problem

E-commerce businesses need to understand sales performance, order fulfillment, customer distribution, payment behavior, and delivery efficiency.

Analyzing order statuses, payment transactions, product categories, and delivery performance separately can make it difficult to identify operational patterns and business trends.

This dashboard brings these metrics together in one interactive report, making it easier to monitor business performance, compare sales contributions, and evaluate delivery efficiency.

## 5. Goals of the Dashboard

The main objectives are:

- Monitor overall orders, delivered orders, and payment value.
- Analyze order status distribution.
- Track monthly order trends.
- Understand revenue distribution across payment methods.
- Identify top-performing product categories.
- Compare sales contribution across customer states.
- Monitor on-time and late delivery performance.
- Calculate average delivery delay for late deliveries.
- Track late delivered orders over time.
- Enable interactive analysis through Order Date filters.

## 6. Dashboard Features & Visual Walkthrough

### Page 1 – Sales & Delivery Overview

**Sales & Delivery Overview**

**A. Key Performance Indicators (KPI Cards)**

The dashboard displays important business metrics:

- Total Orders
- Total Status Orders
- Total Revenue
- Cancelled Orders
- Shipped Orders
- Processing Orders
- Invoiced Orders
- Unavailable Orders
- Approved Orders
- Created Orders
- Delivered Orders
- Average Delivery Delay (Days)
- On-Time Delivered Orders
- Late Delivered Orders
- On-Time Delivery %
- Late Delivery %

These KPIs provide a quick overview of sales activity, order fulfillment, and delivery performance.

**B. Order Status Distribution**

A horizontal bar chart displays the distribution of orders across different statuses:

- Delivered
- Shipped
- Cancelled
- Processing
- Invoiced
- Unavailable
- Approved

This visual helps compare order fulfillment stages and identify the distribution of order statuses.

**C. Revenue by Payment Type**

A column chart displays payment value distribution across payment methods:

- Credit Card
- Boleto
- Voucher
- Debit Card
- Not Defined

This helps explore customer payment behavior and payment method contribution.

**D. Monthly Order Trend**

A line chart displays monthly order volume based on order purchase dates.

It helps identify changes in order activity and monthly sales patterns.

**E. Order Date Filter**

An interactive date range slicer allows users to select a specific order period and analyze the report for the selected date range.

### Page 2 – Product & Sales Analysis

**Product & Sales Analysis**

**A. Top 10 Product Categories by Sales**

A horizontal bar chart compares the top 10 product categories based on sales value.

It helps identify product categories contributing the most to sales.

**B. Revenue by Payment Type**

A column chart provides another view of payment value distribution across different payment methods.

**C. Sales by Customer State**

A horizontal bar chart compares sales contribution across Brazilian customer states.

It helps identify geographical differences in sales performance.

**D. Late Delivered Orders by Year and Month**

A line chart tracks late delivered orders over time using the order purchase date hierarchy.

It helps explore monthly variations in late delivery volume.

**E. Monthly Revenue Trend**

A line chart visualizes monthly payment value trends over time, helping users identify periods of higher or lower revenue.

**F. Order Date Filter**

An interactive date slicer allows users to filter the report by the selected order period.

## 7. Business Questions & Analytical Use Cases

The dashboard helps explore questions such as:

- How many orders were placed during the selected period?
- What proportion of orders were delivered, shipped, or cancelled?
- Which payment methods contribute the highest payment value?
- Which product categories generate the highest sales?
- Which customer states contribute the most to sales?
- How does order volume change over time?
- What percentage of delivered orders arrived on time?
- How many orders were delivered late?
- What is the average delay among late deliveries?
- How does late delivery volume change over time?
- How do Order Date filters affect the overall KPIs?

## 8. Business Impact & Potential Applications

**Sales Performance Analysis:** Monitor order volume and payment value to support sales performance reviews.

**Order Fulfillment Analysis:** Compare order statuses to understand order processing and fulfillment patterns.

**Product Performance Analysis:** Identify top-performing product categories based on sales value.

**Geographical Analysis:** Explore sales distribution across Brazilian customer states.

**Payment Behavior Analysis:** Understand the contribution of different payment methods.

**Delivery Performance Analysis:** Evaluate on-time delivery, late delivery, and average delay metrics.

**Business Monitoring:** Monitor important business KPIs through a centralized interactive dashboard.

These are potential analytical applications of the dashboard, not claims of verified business outcomes.

## 9. Project Files

| File                                         | Description                        |
| -------------------------------------------- | ---------------------------------- |
| `Brazilian_Ecommerce_Sales_Analysis.pbix`    | Power BI dashboard project         |
| `Brazilian E-commerce sales analytics 1.JPG` | Page 1 – Sales & Delivery Overview |
| `Brazilian E-commerce sales analytics 2.JPG` | Page 2 – Product & Sales Analysis  |
| `README.md`                                  | Project documentation              |

*The PBIX report will be provided through the repository's GitHub Releases section.*

## 10. How to Explore the Dashboard

1. Open the repository on GitHub.
2. View the dashboard preview images.
3. Download the Power BI report from the Releases section once published.
4. Open the file using Microsoft Power BI Desktop.
5. Explore both report pages and interact with the Order Date filters and visualizations.

## 11. Project Status

- [x] Brazilian E-Commerce dataset imported from Kaggle.
- [x] Data preparation and data type validation.
- [x] Data relationships established.
- [x] DAX measures and calculated columns created.
- [x] Order status analysis completed.
- [x] Sales and payment analysis completed.
- [x] Delivery performance calculations completed.
- [x] KPI cards and analytical visuals developed.
- [x] Order Date filters added to both pages.
- [x] Dashboard visual review completed.
- [x] Dashboard preview images added to the repository.
- [x] PBIX report uploaded through GitHub Releases.
- [x] Final project documentation published.

---

**Developed by:** Naveen Sonkar

**Tools:** Power BI | Power Query | DAX | Data Modeling | Data Visualization&#x20;
