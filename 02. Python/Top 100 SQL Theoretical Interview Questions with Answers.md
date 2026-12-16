# Top 100 SQL Questions with Answers

## Part 1: SQL Fundamentals


### 1. What is SQL?
> **Ans:** SQL (Structured Query Language) is a standard programming language used for managing and manipulating relational databases. It allows users to create, read, update, and delete data in a database.

---

### 2. What is a Database?
> **Ans:** A database is an organized collection of structured information or data stored electronically.

---

### 3. What is DBMS?
> **Ans:** DBMS (Database Management System) is software that allows users to create, maintain, and manage databases.

---

### 4. What is RDBMS?
> **Ans:** RDBMS (Relational Database Management System) is a type of DBMS that stores data in a structured format using tables, rows, and columns.

---

### 5. What is the difference between DBMS and RDBMS?
> **Ans:** The main difference is that DBMS is a general term for any database management system, while RDBMS specifically refers to a database management system that uses the relational model to store and manage data.

---

### 6. What are the different types of SQL commands?
> **Ans:** The different types of SQL commands are DDL (Data Definition Language), DML (Data Manipulation Language), DQL (Data Query Language), DCL (Data Control Language), and TCL (Transaction Control Language).

---

### 7. What is DDL?
> **Ans:** DDL (Data Definition Language) is a subset of SQL used to define and modify the structure of database objects such as tables, indexes, and constraints.

---

### 8. What is DML?
> **Ans:** DML (Data Manipulation Language) is a subset of SQL used to retrieve, insert, update, and delete data in the database.

---

### 9. What is DQL?
> **Ans:** DQL (Data Query Language) is a subset of SQL used to retrieve data from the database.
---

### 10. What is DCL?
> **Ans:** DCL (Data Control Language) is a subset of SQL used to control access to data in the database.

---

### 11. What is TCL?
> **Ans:** TCL (Transaction Control Language) is a subset of SQL used to manage transactions in the database.

---

### 12. What is a Table?
> **Ans:** A table is a collection of related data entries that are organized in rows and columns.

---

### 13. What is a Record and Field?
> **Ans:** A record is a row in a table that contains all the information about an entity, while a field is a column in a table that represents a specific attribute of an entity.

---

### 14. What is a Schema?
> **Ans:** A schema is a logical container for database objects such as tables, views, and indexes.
---

### 15. What is a Constraint?
> **Ans:** A constraint is a rule that is applied to a column or a table to enforce data integrity.
---

### 16. What are the different types of SQL constraints?
> **Ans:** The different types of SQL constraints are NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, and CHECK.
---

### 17. What is a Primary Key?
> **Ans:** A primary key is a column or a combination of columns that uniquely identifies each row in a table.
---

### 18. What is a Foreign Key?
> **Ans:** A foreign key is a column or a combination of columns that references the primary key of another table.
---

### 19. What is a Unique Key?
> **Ans:** A unique key is a column or a combination of columns that uniquely identifies each row in a table, but allows NULL values.
---

### 20. What is the difference between Primary Key and Unique Key?
> **Ans:** The main difference between a primary key and a unique key is that a primary key cannot contain NULL values, while a unique key can contain NULL values.

## Part 2: SQL Keys and Constraints

---

### 21. What is a Candidate Key?
> **Ans:** A candidate key is a column or a combination of columns that can uniquely identify each row in a table and does not contain any redundant information.

---

### 22. What is a Super Key?
> **Ans:** A super key is a column or a combination of columns that can uniquely identify each row in a table, but may contain additional attributes that are not necessary for unique identification.

---

### 23. What is an Alternate Key?
> **Ans:** An alternate key is a candidate key that is not chosen as the primary key.
---

### 24. What is a Composite Key?
> **Ans:** A composite key is a combination of two or more columns that uniquely identify each row in a table.

---

### 25. What is a Natural Key?
> **Ans:** A natural key is a column or a combination of columns that has a meaningful value and can be used to uniquely identify each row in a table.

---

### 26. What is a Surrogate Key?
> **Ans:** A surrogate key is a synthetic key that has no business meaning and is used to uniquely identify each row in a table.
---

### 27. What is the difference between Primary Key and Foreign Key?
---

### 28. Can a table have multiple Primary Keys?
---

### 29. Can a Foreign Key contain NULL values?
---

### 30. What is the difference between UNIQUE and NOT NULL constraints?

## Part 3: SQL Joins and Relationships

---

### 31. What is a JOIN in SQL?
---

### 32. What are the different types of SQL JOINs?
---

### 33. What is an INNER JOIN?
---

### 34. What is a LEFT JOIN?
---

### 35. What is a RIGHT JOIN?
---

### 36. What is a FULL OUTER JOIN?
---

### 37. What is a CROSS JOIN?
---

### 38. What is a SELF JOIN?
---

### 39. What is the difference between INNER JOIN and LEFT JOIN?
---

### 40. What is the difference between UNION and JOIN?
---

### 41. What is a One-to-One relationship?
---

### 42. What is a One-to-Many relationship?
---

### 43. What is a Many-to-Many relationship?
---

### 44. What is a Cartesian Product?
---

### 45. What happens when we join two tables without a join condition?

## Part 4: SQL Functions and Clauses

---

### 46. What is the difference between WHERE and HAVING?
---

### 47. What is the difference between GROUP BY and ORDER BY?
---

### 48. What is the difference between DISTINCT and GROUP BY?
---

### 49. What are Aggregate Functions?
---

### 50. What are Scalar Functions?
---

### 51. What is the difference between COUNT(\) and COUNT(column_name)?
---

### 52. What is the difference between COUNT(1) and COUNT(\)?
---

### 53. What is the purpose of the COALESCE() function?
---

### 54. What is the difference between NULL and Zero?
---

### 55. What is the difference between IS NULL and = NULL?
---

### 56. What is the purpose of the CASE statement?
---

### 57. What is the difference between CHAR and VARCHAR?
---

### 58. What is the difference between DELETE, TRUNCATE, and DROP?
---

### 59. What is the difference between IN and EXISTS?
---

### 60. What is the difference between BETWEEN and IN?

## Part 5: Subqueries and Advanced SQL

---

### 61. What is a Subquery?
---

### 62. What are the different types of Subqueries?
---

### 63. What is a Correlated Subquery?
---

### 64. What is the difference between Correlated and Non-Correlated Subqueries?
---

### 65. What is a CTE?
---

### 66. What is the difference between CTE and Subquery?
---

### 67. What is a Recursive CTE?
---

### 68. What is a View?
---

### 69. What is the difference between View and Table?
---

### 70. What is a Materialized View?
---

### 71. What is the difference between View and Materialized View?
---

### 72. What is a Temporary Table?
---

### 73. What is the difference between Temporary Table and CTE?
---

### 74. What is a Window Function?
---

### 75. What is the difference between Aggregate and Window Functions?

## Part 6: Indexing and Query Optimization

---

### 76. What is an Index in SQL?
---

### 77. Why do we use Indexes?
---

### 78. What are the different types of Indexes?
---

### 79. What is a Clustered Index?
---

### 80. What is a Non-Clustered Index?
---

### 81. What is the difference between Clustered and Non-Clustered Indexes?
---

### 82. What is a Composite Index?
---

### 83. What is a Unique Index?
---

### 84. What is Index Scanning?
---

### 85. What is Index Seeking?
---

### 86. What is a Full Table Scan?
---

### 87. What is Query Optimization?
---

### 88. What is an Execution Plan?
---

### 89. What is Query Cost?
---

### 90. How do Indexes affect INSERT, UPDATE, and DELETE operations?

## Part 7: Transactions and Database Concepts

---

### 91. What is a Transaction?
---

### 92. What are ACID properties?
---

### 93. What is COMMIT?
---

### 94. What is ROLLBACK?
---

### 95. What is SAVEPOINT?
---

### 96. What is Database Normalization?
---

### 97. What are 1NF, 2NF, and 3NF?
---

### 98. What is Denormalization?
---

### 99. What is Deadlock?
---

### 100. What are Isolation Levels in SQL?
---

### 