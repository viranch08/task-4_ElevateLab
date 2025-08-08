# 🍕 Pizza Sales SQL Project

This project focuses on solving real-world business questions using SQL for a fictional pizza sales dataset. The queries span from basic to advanced difficulty and are designed to extract actionable insights for decision-makers.

## 📂 Project Overview

The project covers:

- Writing efficient SQL queries to analyze pizza sales data
- Using aggregation, filtering, joins, date/time functions, and window functions
- Understanding sales trends, customer preferences, and revenue distribution

## 📌 Dataset Assumptions

The dataset includes the following tables:

- `orders`: contains order IDs, timestamps, and order details
- `order_details`: line items in each order (pizza, quantity)
- `pizzas`: pizza details (size, price, category, etc.)
- `pizza_types`: descriptive metadata for each pizza

> Note: The actual schema may vary, but the queries were designed to reflect a typical pizza sales structure.

## 🧠 Solved SQL Tasks

### 🟢 Basic Queries

- ✅ Total number of orders placed  
- ✅ Total revenue generated from pizza sales  
- ✅ Highest-priced pizza  
- ✅ Most common pizza size ordered  
- ✅ Top 5 most ordered pizza types by quantity  

### 🟡 Intermediate Queries

- ✅ Total quantity ordered per pizza category  
- ✅ Distribution of orders by hour of the day  
- ✅ Category-wise distribution of pizzas  
- ✅ Average number of pizzas ordered per day  
- ✅ Top 3 most ordered pizza types based on revenue  

### 🔴 Advanced Queries

- ✅ Percentage contribution of each pizza type to total revenue  
- ✅ Cumulative revenue generated over time  
- ✅ Top 3 most ordered pizza types by revenue per category  

## 📊 Key Learnings

- Mastery of `JOIN`, `GROUP BY`, `ORDER BY`, `CASE`, and subqueries  
- Applied time-based analysis using `HOUR()` and `DATE()` functions  
- Implemented revenue analytics using aggregation and window functions  
- Gained insights into customer and product behavior


FROM order_details od
JOIN pizzas p ON od.pizza_id = p.pizza_id;
