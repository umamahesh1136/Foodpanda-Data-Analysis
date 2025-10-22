# 🥡 Foodpanda Data Analysis  

![Python](https://img.shields.io/badge/Python-3.10-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-orange.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green.svg)
![EDA](https://img.shields.io/badge/Stage-Exploratory%20Data%20Analysis-yellow.svg)

---

## 📘 Overview  

This project dives into **Foodpanda’s delivery data** to uncover how delivery times, prices, and restaurant performance interact.  
The aim was to clean raw data, explore patterns, visualize insights, and summarize everything in a concise presentation.

***

## Project Overview
Analyzes how customers interact with Foodpanda—demographics, orders, preferences, loyalty & retention.  
Supports customer segmentation, restaurant optimization, and improved delivery satisfaction.

**Author:** G. Uma Mahesh  
**Data:** 6,000 rows × 20 columns (8 numerical, 12 categorical/date)  
**Goal:** Actionable insights for Foodpanda operations & personalized customer experience.

***

## Table Structure

| S.No | Column Name       | Missing Values | Data Type     | Data Quality Issue | Cleaning/Preprocessing   | Importance                              |
|------|------------------|----------------|---------------|--------------------|-------------------------|-----------------------------------------|
|  1   | Gender           | 0              | Categorical   | No                 | Encoding                | Customer segmentation                   |
|  2   | Age              | 0              | Categorical   | No                 | Grouping                | Ordering trends by age group            |
|  3   | City             | 0              | Categorical   | No                 | Encoding                | Location-based insights                 |
|  4   | Signup Date      | 0              | Datetime      | No                 | Feature Extraction       | Customer lifetime tracking              |
|  5   | Restaurant Name  | 0              | Categorical   | No                 | Standardization          | Restaurant performance analysis         |
| ...  | ...              | ...            | ...           | ...                | ...                     | ...                                     |

*See full table in project documentation.*

***

## Key Findings

- **Balanced Dataset:** No missing values or duplicates.
- **Customer Diversity:** Near-equal male/female split; mix of teenagers, adults, seniors; orders from multiple cities.
- **Popular Chains & Items:** Subway slightly leads; Pasta, Sandwich, Pizza are top choices.
- **Payment & Loyalty:** Digital (Card/Wallet) most used, but Cash is significant; steady loyalty/rewards use.
- **Order Patterns:** Most have 2–4 items, avg value ~₹800, some outliers.
- **Ratings & Satisfaction:** Ratings mainly 3–4; generally positive.
- **Churn Detection:** Balanced active/inactive customers; slight city differences.
- **Operational Efficiency:** Most deliveries on time; a few delays/cancellations.

***

## Core Problem Statements

1. **Top Cuisines & Restaurants:** Which are most popular?
2. **Delivery vs Ratings:** Is faster delivery correlated with higher ratings?
3. **Drivers of Order Value:** How do price, quantity, loyalty points, and frequency relate?
4. **Demographics & Ordering:** Age/gender/city effects.
5. **Retention & Churn:** Loyalty points and order frequency impact.
6. **Peak Demand:** When do orders spike (hour, weekday)?

***

## Future Scope

- Predictive models: demand, churn, lifetime value.
- Personalized recommendations (restaurants, cuisines, offers).
- Dashboard for live satisfaction/delivery analysis.
- Loyalty and retention optimization.

***

## 🧩 Dataset Structure  

| Column Name         | Description                  | Example        |
|---------------------|-----------------------------|----------------|
| **Order_ID**        | Unique order identifier      | `ORD_20415`    |
| **Restaurant_Name** | Name of the restaurant       | `Spice Hub`    |
| **Cuisine_Type**    | Type of cuisine served       | `Chinese`      |
| **City**            | Delivery city                | `Bengaluru`    |
| **Price**           | Total bill amount (₹)        | `420`          |
| **Delivery_Time**   | Delivery duration (minutes)  | `29`           |
| **Rating**          | Customer feedback rating     | `4.1`          |
| **Order_Date**      | Date of order                | `2023-07-22`   |

***

## 📊 Process  

| Step | Focus                 | Description                                                            |
|------|----------------------|------------------------------------------------------------------------|
| 1️⃣   | **Data Cleaning**    | Removed missing values, fixed text formats, and corrected outliers.     |
| 2️⃣   | **Exploration**      | Analyzed order volume by cuisine, city, and restaurant.                |
| 3️⃣   | **Visualization**    | Used bar charts, box plots, and heatmaps to reveal trends.             |
| 4️⃣   | **Insights & Presentation** | Summarized findings with visuals & PowerPoint slides.         |

***

## 🧰 Tools & Libraries  

| Tool                     | Purpose                     |
|--------------------------|-----------------------------|
| **Python (Jupyter)**     | Main analysis environment   |
| **Pandas, NumPy**        | Data manipulation           |
| **Matplotlib, Seaborn**  | Visualization               |
| **PowerPoint (PPTX)**    | Presenting results          |
| **HTML Report**          | Final export & sharing      |

***


***

## 👤 Author  

**Uma Mahesh**  
Aspiring Data Analyst | Sports & Business Analytics Enthusiast  
📧 umamahesh1136@gmail.com -  🌐 www.linkedin.com/in/umamahesh01