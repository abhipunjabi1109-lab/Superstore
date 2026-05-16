# Superstore
# 📊 Superstore Sales Dataset Analysis

## 📌 Project Overview

This project contains SQL analysis and data exploration performed on the **Superstore Sales Dataset**. The dataset is widely used for practicing:

* SQL Queries
* Data Analysis
* Business Insights
* Dashboard Preparation
* Data Cleaning
* Reporting & Visualization

The project includes beginner to advanced SQL queries covering filtering, aggregation, joins, subqueries, CTEs, window functions, case statements, and business analysis.

---

# 🗂 Dataset Information

## Dataset Name

**Superstore Dataset**

## Dataset Type

Retail / E-commerce Sales Data

## Main Objective

Analyze sales, profit, customer behavior, regional performance, discounts, and product trends.

---

# 📁 Dataset Columns

| Column Name   | Description             |
| ------------- | ----------------------- |
| Order_ID      | Unique order identifier |
| Order_Date    | Date of order placed    |
| Ship_Date     | Shipping date           |
| Customer_Name | Name of customer        |
| Segment       | Customer segment        |
| Country       | Customer country        |
| City          | Customer city           |
| State         | Customer state          |
| Region        | Sales region            |
| Product_Name  | Product name            |
| Category      | Product category        |
| Sub_Category  | Product sub-category    |
| Sales         | Total sales amount      |
| Quantity      | Quantity sold           |
| Discount      | Discount applied        |
| Profit        | Profit earned           |

---

# 🎯 Project Goals

* Practice SQL from beginner to advanced level
* Perform business analysis using SQL
* Generate sales and profit insights
* Learn window functions and CTEs
* Build interview-ready SQL projects
* Prepare datasets for Power BI/Tableau dashboards

---

# 🛠 Tools & Technologies

| Tool               | Purpose                 |
| ------------------ | ----------------------- |
| MySQL              | Database querying       |
| SQL                | Data analysis           |
| GitHub             | Project hosting         |
| Excel/CSV          | Dataset source          |
| Power BI / Tableau | Dashboard visualization |

---

# 📚 SQL Topics Covered

## 🔹 Beginner Level

* SELECT
* WHERE
* ORDER BY
* LIMIT
* DISTINCT
* LIKE
* BETWEEN
* IN

## 🔹 Intermediate Level

* GROUP BY
* HAVING
* Aggregate Functions
* CASE Statements
* Date Functions
* Subqueries

## 🔹 Advanced Level

* Common Table Expressions (CTEs)
* Window Functions
* RANK()
* DENSE_RANK()
* ROW_NUMBER()
* LEAD() & LAG()
* Running Totals
* Moving Averages
* Complex Business Analytics

---

# 📈 Business Questions Solved

Some important business problems solved in this project:

* Which region generates maximum sales?
* Which products create the highest profit?
* Which states are loss-making?
* Who are the top customers?
* What is the impact of discount on profit?
* Which category performs best?
* Which products are frequently ordered?
* Monthly and yearly sales analysis
* Shipping performance analysis
* Customer lifetime value analysis

---

# 🔥 Sample SQL Queries

```sql
-- Total Sales by Region
SELECT Region,
       SUM(Sales) AS Total_Sales
FROM superstore
GROUP BY Region;
```

```sql
-- Top 5 Customers by Sales
SELECT Customer_Name,
       SUM(Sales) AS Total_Sales
FROM superstore
GROUP BY Customer_Name
ORDER BY Total_Sales DESC
LIMIT 5;
```

```sql
-- Loss Making Products
SELECT Product_Name,
       SUM(Profit) AS Total_Profit
FROM superstore
GROUP BY Product_Name
HAVING SUM(Profit) < 0;
```

---

# 📊 Key Insights

* Technology category often generates higher profits.
* High discounts can reduce profitability.
* Certain states consistently generate losses.
* Repeat customers contribute significantly to sales.
* Regional sales performance varies significantly.

---

# 🚀 Future Improvements

* Create Power BI Dashboard
* Add Tableau Visualization
* Build Predictive Analytics Models
* Add Python Data Analysis
* Perform Customer Segmentation
* Sales Forecasting using Machine Learning

---

# 📂 Repository Structure

```bash
Superstore-SQL-Project/
│
├── Dataset/
│   └── Superstore.csv
│
├── SQL Queries/
│   ├── Beginner.sql
│   ├── Intermediate.sql
│   ├── Advanced.sql
│   └── Interview_Questions.sql
│
├── Dashboard/
│   └── PowerBI.pbix
│
├── README.md
│
└── Insights/
    └── Business_Insights.md
```

---

# 💡 Learning Outcomes

By completing this project, you will learn:

* Real-world SQL problem solving
* Business-oriented data analysis
* Advanced SQL optimization
* Writing production-level queries
* Analytical thinking for data science

---

# 🤝 Contribution

Contributions, suggestions, and improvements are welcome.

If you find this project helpful, feel free to ⭐ star the repository.

---

# 📬 Contact

For collaboration or feedback:

* LinkedIn: Add your LinkedIn profile
* GitHub: Add your GitHub username

---

# ⭐ Support

If you liked this project:

✅ Star the repository
✅ Fork the project
✅ Share with others learning SQL

---

# 🏁 Conclusion

This project is a complete SQL practice and business analysis project built using the Superstore dataset. It helps strengthen SQL concepts from beginner to advanced level while solving real business problems.
