# SQL Sales Funnel Analysis

## Project Overview

This project focuses on e-commerce funnel analysis using SQL.

---

## Dataset

The dataset contains user event data from an e-commerce platform, including the following fields:

* event_id
* user_id
* event_type
* event_date
* product_id
* amount
* traffic_source

---

## Project Structure

```
sql-sales-funnel-analysis
¦
+-- data
¦   +-- user_events.csv
¦
+-- sql
¦   +-- sales_funnel_analysis.sql
¦
+-- README.md
```

---

## Conversion Rate Analysis

Conversion rates are calculated between each funnel stage: View to Cart, Cart to Checkout, Checkout to Payment, Payment to Purchase and Overall

---

## Traffic Source Analysis

The project evaluates funnel performance by traffic source, including: Number of users per source, Cart conversion rate by source, Purchase conversion rate by source, Cart to Purchase conversion rate

---

## Time to Conversion Analysis

This analysis measures how long users take to convert: Average time from page view to add to cart, Average time from add to cart to purchase, Total average time from first visit to purchase

---

## Revenue Analysis

Revenue metrics calculated include: Total revenue, Total orders, Average order value, Revenue per buyer, Revenue per visitor