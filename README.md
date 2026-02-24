# Sales Data Analysis Using MySQL

## Project Overview

This project focuses on analyzing a **Sales Dataset across different regions** using **MySQL**.
The objective is to practice SQL concepts and perform business analysis such as sales performance, regional comparison, customer behavior, and marketing insights.

The project demonstrates real-world **Data Analyst SQL skills** including data retrieval, aggregation, joins, filtering, and advanced analytics queries.

---

## Project Objectives

* Understand relational database structure
* Perform sales analysis using SQL
* Practice real industry SQL queries
* Generate business insights from raw data
* Strengthen Data Analyst portfolio

---

## Dataset Description

The project uses multiple related tables:

| Table Name   | Description                        |
| ------------ | ---------------------------------- |
| `accounts`   | Customer account details           |
| `orders`     | Sales transactions and revenue     |
| `region`     | Regional information               |
| `sales_reps` | Sales representatives data         |
| `web_events` | Marketing and website interactions |

---

## Database Schema

Relationships between tables:

* One **Region → Many Sales Representatives**
* One **Sales Representative → Many Accounts**
* One **Account → Many Orders**
* One **Account → Many Web Events**

```
Region → Sales_Reps → Accounts → Orders
                           ↓
                       Web_Events
```

---

## Tools & Technologies

* MySQL
* SQL Queries
* GitHub
* Relational Database Concepts

---

## SQL Concepts Covered

### 10 Basic Queries

* SELECT statements
* Filtering using WHERE
* Sorting results
* LIMIT clause
* DISTINCT values

### 10 Intermediate Queries

* GROUP BY
* Aggregate Functions (SUM, AVG, COUNT)
* INNER JOIN
* LEFT JOIN
* Data aggregation by region and account

### 5 Advanced Queries

* Window Functions
* Ranking
* Running totals
* Subqueries
* Business performance analysis

---

## Analysis Performed

✔ Total sales analysis
✔ Regional sales comparison
✔ Top performing accounts
✔ Sales representative performance
✔ Marketing channel effectiveness
✔ Customer activity tracking

---

## Project Structure

```
Sales-SQL-Project/
│
├── datasets/
│   ├── accounts.csv
│   ├── orders.csv
│   ├── region.csv
│   ├── sales_reps.csv
│   └── web_events.csv
│
├── sql_queries/
│   ├── basic_queries.sql
│   ├── intermediate_queries.sql
│   └── advanced_queries.sql
│
└── README.md
```

---

## How to Run the Project

1. Install MySQL
2. Create a database

```sql
CREATE DATABASE sales_analysis;
USE sales_analysis;
```

3. Import CSV datasets into MySQL tables
4. Run SQL query files
5. Analyze results

---

## Conclusion

This project demonstrates how SQL can be used to analyze sales data and generate meaningful business insights. By working with multiple related tables, we performed data filtering, aggregation, joins, and advanced analysis to understand sales performance across different regions.

Through this project, key insights were gained about customer activity, regional sales trends, and sales representative performance. It also helped strengthen practical SQL skills and improved understanding of real-world data analysis workflows.

Overall, this project highlights the importance of SQL in data analysis and serves as a strong foundation for future analytics and dashboard projects.
