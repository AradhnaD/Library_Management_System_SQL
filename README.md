# 📚 Library Management System | SQL

A MySQL project that models a small library: books, members, and borrowing transactions. It includes the database schema, sample data, and **20 SQL queries** covering filtering, aggregation, date handling, joins, inventory analysis, and member activity analysis.

**Tools:** MySQL, MySQL Workbench

---

## 🗂️ Repository Contents

| File | Description |
|------|-------------|
| `libraryDB.sql` | Table creation, sample data, and all 20 queries |
| `libraryDB_DIAGRAM.mwb` | ER diagram (MySQL Workbench model) |
| `Library_Management_SQL_Queries_1-20.pdf` / `.docx` | Documentation: each query with output screenshot, explanation, and business use |

---

## 🧱 Database Schema

**Books**
`book_id (PK)`, `title`, `author`, `category`, `price`, `available_copies`

**Members**
`member_id (PK)`, `member_name`, `city`, `join_date`

**Borrowings**
`borrowing_id (PK)`, `book_id (FK → Books)`, `member_id (FK → Members)`, `borrow_date`, `due_date`, `return_date`

**Relationships:** One member can have many borrowings, and one book can appear in many borrowings (Books and Members are linked through Borrowings).

**Sample data:** 8 books, 5 members, 10 borrowing records.

---

## 🔍 Queries Covered

| # | Task | SQL Concepts |
|---|------|--------------|
| 1 | Display all books | `SELECT *` |
| 2 | Books in the Technology category | `WHERE` |
| 3 | Books costing more than ₹400 | `WHERE` with comparison |
| 4 | Currently unavailable books | `WHERE available_copies = 0` |
| 5 | Members from Mumbai | `WHERE` |
| 6 | Titles containing "data" | `LIKE` with wildcards |
| 7 | Total number of books | `COUNT(*)` |
| 8 | Average book price | `AVG`, `ROUND` |
| 9 | Number of books per category | `GROUP BY`, `ORDER BY` |
| 10 | Categories with more than one title | `HAVING` |
| 11 | Borrow dates in DD-MM-YYYY | `DATE_FORMAT` |
| 12 | Unreturned books due in next 7 days | `CURDATE`, `DATE_ADD`, `BETWEEN`, `IS NULL` |
| 13 | Days a book is overdue | `DATEDIFF` |
| 14 | Overdue fines at ₹5/day | `JOIN`, `DATEDIFF`, calculated column |
| 15 | Borrowing records with member & book names | `INNER JOIN` (3 tables) |
| 16 | Books not yet returned | `JOIN`, `IS NULL` |
| 17 | Times each book was borrowed | `GROUP BY`, `COUNT` |
| 18 | Top 2 most borrowed books | `JOIN`, `GROUP BY`, `LIMIT` |
| 19 | Total inventory value | `SUM(price * available_copies)` |
| 20 | Members who never borrowed | `LEFT JOIN`, `IS NULL` |

---

## 🚀 How to Run

1. Open **MySQL Workbench** (or any MySQL client).
2. Create the database:
   ```sql
   CREATE DATABASE libraryDB;
   ```
3. Open `libraryDB.sql` and run it. It creates the tables, inserts the sample data, and runs the queries.
4. Run each query individually to see its output.

> **Note:** Queries 12, 13, and 14 use `CURDATE()`, so their results depend on the date you run them. The sample dates are in 2026.

---

## 💡 Sample Insights

- **Rich Dad Poor Dad** is the only title with zero available copies.
- **Technology** is the largest category (3 books).
- **SQL Basics** and **Python Programming** are the most borrowed titles (2 borrowings each).
- Total value of available inventory: **₹7,250**.

---

## 🎯 Skills Demonstrated

- Database design with primary and foreign keys
- Data filtering, sorting, and pattern matching
- Aggregation and grouping (`COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`)
- Date functions for due-date tracking and fine calculation
- Multi-table `INNER JOIN` and `LEFT JOIN`
- Translating business questions into SQL

---

👤 Author
Your Name:ARADHANA DESHMUKH
http://www.linkedin.com/in/aradhanad|  https://github.com/AradhnaD/Library_Management_System_SQL| Email:aradhna074@gmail.com
