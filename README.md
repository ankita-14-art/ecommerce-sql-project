Overview

This project demonstrates the design and implementation of a relational database for an E-commerce platform.
It stores information about customers, products, orders, and payments, and provides insights into sales and customer behavior using SQL queries.
The project highlights skills in:
Database design (DDL)
Data management (DML)
Writing analytical SQL queries
Generating business insights
🗂️ Database Schema

The database consists of four main tables:
1. Customers – stores customer details (ID, Name, Email, City).
2. Products – stores product catalog (ID, Name, Category, Price).
3. Orders – stores customer orders (Order ID, Customer ID, Product ID, Quantity, Date).
4. Payments – stores payment information (Payment ID, Order ID, Amount, Status).
⚙️ Features
✅ Create and manage database tables
✅ Insert sample data for testing
✅ Write queries for:
Total revenue
Top 5 customers by spending
Most popular products
Orders within a specific date range
Payment status tracking

🧑‍💻 Example Queries

1️⃣ Total Revenue
SELECT SUM(amount) AS Total_Revenue
FROM Payments
WHERE status = 'Completed';
2️⃣ Top 5 Customers by Spending
SELECT c.customer_name, SUM(p.amount) AS Total_Spent
FROM Customers c
JOIN Orders o ON c.customer_id = o.customer_id
JOIN Payments p ON o.order_id = p.order_id
WHERE p.status = 'Completed'
GROUP BY c.customer_name
ORDER BY Total_Spent DESC
LIMIT 5;
3️⃣ Most Popular Product
SELECT p.product_name, SUM(o.quantity) AS Total_Sold
FROM Products p
JOIN Orders o ON p.product_id = o.product_id
GROUP BY p.product_name
ORDER BY Total_Sold DESC
LIMIT 1;

🚀 How to Run
1. Clone this repository:
git clone https://github.com/ankita-14-art/ecommerce-sql-project.git
2. Open MySQL Workbench (or any SQL client).
3. Copy-paste the SQL script to create tables and insert data.
4. Run the queries to analyze results.
📊 Insights we Can Generate
Which customers bring the most revenue?
Which products are best-sellers?
Monthly/weekly sales trends
How many orders are pending or completed?
✨ Tech Stack
Database: MySQL
Language: SQL

📌 Author
👩‍💻 Ankita Dash
📧 [Email](ankita.rmdash@gmail.com)
🔗 [Linkedin](https://www.linkedin.com/in/ankita-dash-74b12532a)
