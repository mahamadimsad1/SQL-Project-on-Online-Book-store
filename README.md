# SQL-Project-on-Online-Book-store
A complete SQL database project demonstrating database design, data import using \copy, and 20+ real-world SQL queries including joins, filtering, aggregation, grouping, and advanced analytics. Built using PostgreSQL with clean schema, sample dataset, and optimized queries.
📚 Online Bookstore — SQL Project

This project demonstrates a complete SQL-based online bookstore system using PostgreSQL.
It includes:

✔ Database schema
✔ Data import
✔ 20+ SQL queries (basic + advanced)
✔ Joins, aggregation, filtering, grouping, ordering
📁 Project Structure
Online-Bookstore-SQL-Project/
│
├── schema/
│   └── create_tables.sql
│
├── data/
│   ├── Books.csv
│   ├── Customers.csv
│   └── Orders.csv
│
├── queries/
│   ├── basic_queries.sql
│   └── advanced_queries.sql
│
└── full_project.sql

🏗 Database Schema

The database contains 3 tables:

1️⃣ Books

Book_ID

Title

Author

Genre

Published_Year

Price

Stock

2️⃣ Customers

Customer_ID

Name

Email

Phone

City

Country

3️⃣ Orders

Order_ID

Customer_ID (FK)

Book_ID (FK)

Order_Date

Quantity

Total_Amount

📥 Importing Data

Use:

\COPY Books FROM 'data/Books.csv' DELIMITER ',' CSV HEADER;
\COPY Customers FROM 'data/Customers.csv' DELIMITER ',' CSV HEADER;
\COPY Orders FROM 'data/Orders.csv' DELIMITER ',' CSV HEADER;

🧠 Sample Queries Included
🔹 Basic Queries

Find all Fiction books

Customers from Canada

Books published after 1950

Orders from November 2023

Total stock

Most expensive book

🔹 Advanced Queries

Books sold by genre

Most frequently ordered book

Customers with 2+ orders

Stock remaining after orders

Revenue calculation

Top 3 most expensive fantasy books




Basic Queries
1) Retrieve all books in the "Fiction" genre
2) Find books published after the year 1950
3) List all customers from the Canada
4) Show orders placed in November 2023
5) Retrieve the total stock of books available
6) Find the details of the most expensive book
7) Show all customers who ordered more than 1 quantity of a book
8) Retrieve all orders where the total amount exceeds $20
9) List all genres available in the Books table
10) Find the book with the lowest stock
11) Calculate the total revenue generated from all orders
Advance Queries
1) Retrieve the total number of books sold for each genre
2) Find the average price of books in the "Fantasy" genre
3) List customers who have placed at least 2 orders
4) Find the most frequently ordered book
5) Show the top 3 most expensive books of 'Fantasy' Genre
6) Retrieve the total quantity of books sold by each author
7) List the cities where customers who spent over $30 are located
8) Find the customer who spent the most on orders
9) Calculate the stock remaining after fulfilling all orders
