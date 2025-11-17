# Task 3 – Basic SELECT Queries (Library Database)

##  Overview
This task demonstrates basic SQL commands such as:
- SELECT *
- SELECT specific columns
- WHERE filtering
- LIKE
- BETWEEN
- ORDER BY
- LIMIT
- DISTINCT
- Aliasing

A sample **Library Management System** database is used for practice.

-------------------------------------------------------------------------------

## Database Tables

### 1. books
| Column | Type |
|--------|------|
| book_id | INT (PK) |
| title | VARCHAR |
| author | VARCHAR |
| genre | VARCHAR |
| price | DECIMAL |
| published_year | INT |

### 2. members
| Column | Type |
|--------|------|
| member_id | INT (PK) |
| name | VARCHAR |
| city | VARCHAR |
| join_date | DATE |

--------------------------------------------------------------------------------------

## Sample SQL Queries

### Select all books

SELECT * FROM books;

### Select specific fields
SELECT title, author FROM books;

### Filter books by genre
SELECT * FROM books WHERE genre = 'Fiction';

### Search using LIKE
SELECT * FROM books WHERE title LIKE '%Harry%';

### Sort by price (descending)
SELECT * FROM books ORDER BY price DESC;

### Limit results
SELECT * FROM books LIMIT 3;

--------------------------------------------------------------------------------------------
