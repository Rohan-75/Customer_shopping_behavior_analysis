🛒 Customer Shopping Behavior Analysis

Data | SQL | Power BI | Insights | Business Strategy

A comprehensive analytics project focused on uncovering patterns in customer purchasing behavior to improve sales, customer engagement, and strategic decision-making.
This project follows a full data workflow: Python data preparation → SQL analysis → Power BI visualization → Business insights & recommendations.

📌 1. Business Problem

A retail company has observed shifts in customer purchasing patterns across demographics, product categories, and channels. leadership wants to understand:

“How can we leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?”


Business Problem Document

To solve this, we analyze a dataset of 3,900 purchases, learn how different factors influence decisions, and present data-driven recommendations.

📂 2. Project Deliverables

The project includes the following components:

Data Preparation & Modeling (Python) – Cleaning and transforming the dataset.

Data Analysis (SQL) – Running analytical queries to extract meaningful insights.

Interactive Power BI Dashboard – Visualizing trends and customer metrics.

Final Report & Presentation – Summarizing results and business recommendations.

GitHub Repository Structure – Organized code, data, SQL scripts, and visual assets.


Business Problem Document

🧾 3. Dataset Overview

Based on the Customer Shopping Behavior Analysis report:

3,900 rows, 18 columns

Contains demographics, product details, spending patterns, and behavioral features

37 missing values (Review Rating) handled through imputation


Customer Shopping Behavior Anal…

Key Features

Customer info: Age, Gender, Location, Subscription Status

Purchase behavior: Discount Applied, Frequency, Previous Purchases

Product details: Category, Item Purchased, Rating, Shipping Type

🐍 4. Data Preparation (Python)

From the project notebook and report:


Customer Shopping Behavior Anal…

Steps Performed

Loaded dataset using pandas

Explored structure using df.info() and .describe()

Handled missing data via median imputation per category

Standardized column names to snake_case

Feature engineering:

Created age groups

Derived purchase frequency

Database integration: Loaded cleaned table into PostgreSQL

🗄️ 5. SQL Analysis

All queries are included in customer_behavior_sql_queries.sql.


customer_behavior_sql_queries

Key Insights (with evidence from SQL results):
1. Revenue by Gender

Male customers generate more total revenue, but female customers contribute significantly.
(See SQL Result Page 3)


Customer Shopping Behavior Anal…

2. High-Spending Discount Users

839 customers used discounts but still spent above average — great upsell segment.


Customer Shopping Behavior Anal…

3. Top 5 Rated Products

Items with highest satisfaction include Gloves, Sandals, Boots, Hat, Skirt.


Customer Shopping Behavior Anal…

4. Shipping Type Comparison

Express shipping customers spend ~12% more per order.


Customer Shopping Behavior Anal…

5. Subscribers vs Non-Subscribers

Subscribers:

Higher average spend

Account for substantial revenue share


Customer Shopping Behavior Anal…

6. Discount-Dependent Products

Products like Hat, Sneakers, Coat, Sweater, Pants rely heavily on discounts.


Customer Shopping Behavior Anal…

7. Customer Segmentation

Loyal: 3116

Returning: 701

New: 83


Customer Shopping Behavior Anal…

8. Top 3 Products per Category

E.g.:

Accessories → Jewelry, Sunglasses, Belt

Clothing → Blouse, Pants, Shirt


Customer Shopping Behavior Anal…

9. Repeat Buyers & Subscription

Repeat buyers more often convert to subscribers.


Customer Shopping Behavior Anal…

10. Revenue by Age Group

Young adults contribute the highest revenue.


Customer Shopping Behavior Anal…

📊 6. Power BI Dashboard

The Customer Behavior Dashboard visualizes:

Customers by subscription status

Revenue by category and age group

Average purchase amount

Review rating distribution

Shipping behavior


Customer Shopping Behavior Anal…

The .pbix file in this repository contains the full interactive version.

📝 7. Key Business Insights

Based on the analysis (from SQL report and presentation):


Customer-Shopping-Behavior-Anal…

✔ Subscription Strategy

Subscribers spend more and purchase more frequently → Expand subscription perks.

✔ Loyalty Program Potential

A large portion of customers are Loyal, but converting Returning → Loyal can drive growth.

✔ High-Value Discount Users

Some customers spend a lot even with discounts → They may respond well to premium membership offers.

✔ Product Positioning

Top-rated and most-purchased items should be prioritized in marketing campaigns.

✔ Shipping Behavior

Express-shipping customers spend significantly more → Opportunity for priority service upsells.

✔ Targeted Marketing Opportunities

Young adults and middle-aged customers drive most revenue

Offer tailored campaigns by age group and segment

📁 8. Repository Structure
📦 customer-shopping-behavior-analysis
│
├── data/
│   ├── customer_shopping_behavior.csv
│
├── notebooks/
│   ├── Customer_Shopping_Behavior_Analysis.ipynb
│
├── sql/
│   ├── customer_behavior_sql_queries.sql
│
├── dashboard/
│   ├── customer_behavior_dashboard.pbix
│
├── reports/
│   ├── Business Problem Document.pdf
│   ├── Customer Shopping Behavior Analysis.pdf
│   ├── Customer-Shopping-Behavior-Analysis.pptx
│
└── README.md   ← (this file)

🚀 9. How to Run the Project
Python Environment
pip install pandas numpy sqlalchemy psycopg2

Run Notebook

Open Customer_Shopping_Behavior_Analysis.ipynb.

SQL Execution

Load the cleaned dataset into PostgreSQL and execute queries from /sql/customer_behavior_sql_queries.sql.

Dashboard

Open customer_behavior_dashboard.pbix in Power BI Desktop.

🎯 10. Final Recommendations

Summarized from report & presentation:


Customer Shopping Behavior Anal…

 

Customer-Shopping-Behavior-Anal…

Strengthen subscription marketing to increase recurring revenue

Enhance loyalty programs to nurture high-value customers

Optimize discount strategies for margin protection

Promote top-rated products in targeted ads

Improve express shipping incentives

Use data-driven segmentation for personalized outreach
