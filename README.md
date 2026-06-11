# Retail Sales Analysis Using SQL

# Project Overview

This project focuses on analyzing retail sales data using SQL. The goal is to practice database creation, data cleaning, exploratory data analysis (EDA), and business problem solving through SQL queries.

As a Computer Science student specializing in Data Science, I created this project to strengthen my SQL skills and gain hands-on experience with real-world sales datasets.

# Objectives
• Create and manage a retail sales database.

• Clean and validate sales data.

• Perform exploratory data analysis.

• Answer business-related questions using SQL.

• Generate meaningful insights from sales transactions.

# Technologies Used
• PostgreSQL

• SQL

• pgAdmin

 # Database Structure
 
Database Name

sql_project_1

Table Name

retail_sales

# Attributes
| Column Name     | Description              |
| --------------- | ------------------------ |
| transactions_id | Unique transaction ID    |
| sale_date       | Date of sale             |
| sale_time       | Time of sale             |
| customer_id     | Customer ID              |
| gender          | Customer gender          |
| age             | Customer age             |
| category        | Product category         |
| quantity        | Quantity purchased       |
| price_per_unit  | Unit price               |
| cogs            | Cost of goods sold       |
| total_sale      | Total transaction amount |

# Data Cleaning

The following steps were performed:

• Checked total records.

• Identified unique customers.

• Verified product categories.

• Detected missing values.

• Removed records containing null values.

# Exploratory Data Analysis

Some basic analysis performed on the dataset:

• Total number of transactions.

• Number of unique customers.

• Product category distribution.

• Customer demographics.

• Sales trends over time.

# Business Questions Solved
1. Sales made on a specific date

Retrieved all sales made on 05-Nov-2022.

2. Clothing sales analysis

Found transactions where:

• Category = Clothing

• Quantity > 4

• Month = November 2022

3. Category-wise sales

Calculated:

• Total sales

• Total orders

for each product category.

4. Beauty category customers

Calculated the average age of customers purchasing Beauty products.

5. High-value transactions

Identified transactions where sales exceeded ₹1000.

6. Gender-wise transaction analysis

Analyzed transactions by:

• Gender

• Product category

7. Best-selling month

Determined the highest average sales month for each year.

8. Top customers

Identified the top 5 customers based on total spending.

9. Unique customers by category

Calculated the number of distinct customers in each category

10. Shift-based order analysis

Grouped orders into:

| Shift     | Time         |
| --------- | ------------ |
| Morning   | Before 12 PM |
| Afternoon | 12 PM – 5 PM |
| Evening   | After 5 PM   |


and counted total orders in each shift.

# Key Insights
• Clothing and Beauty categories generated significant sales.

• Some customers made high-value purchases above ₹1000.

• Customer purchasing behavior varied across different times of the day.

• Certain months showed stronger sales performance than others.

• A small group of customers contributed a large portion of total revenue.

# How to Run This Project

Step 1: Create Database

Run the database creation script in PostgreSQL.

Step 2: Create Table

Execute the table creation query.

Step 3: Import Dataset

Load the retail sales CSV file into PostgreSQL using pgAdmin.

Step 4: Run SQL Queries

Execute the analysis queries to generate insights.

# Skills Demonstrated
• Database Design

• SQL Query Writing

• Data Cleaning

• Aggregate Functions

• Group By & Having

• Window Functions

• Common Table Expressions (CTEs)

• Business Data Analysis

# Learning Outcome

Through this project, I improved my understanding of:

• SQL fundamentals

• Data cleaning techniques

• Business-focused data analysis

• Query optimization concepts

• Real-world retail data analysis
