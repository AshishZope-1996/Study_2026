
<h1 align="center">Top 100 SQL Questions with Answers</h1>

## Part 1: SQL Fundamentals

### 1. What is SQL?

<!-- <!-- ### Answer -->

> SQL (Structured Query Language) is a standard programming language used for managing and manipulating relational databases. It allows users to create, read, update, and delete data in a database.

---

### 2. What is a Database?

<!-- ### Answer -->

> A database is an organized collection of structured information or data stored electronically.

---

### 3. What is DBMS?

<!-- ### Answer -->

> DBMS (Database Management System) is software that allows users to create, maintain, and manage databases.

---

### 4. What is RDBMS?

<!-- ### Answer -->

> RDBMS (Relational Database Management System) is a type of DBMS that stores data in a structured format using tables, rows, and columns.

---

### 5. What is the difference between DBMS and RDBMS?

<!-- ### Answer -->

> The main difference is that DBMS is a general term for any database management system, while RDBMS specifically refers to a database management system that uses the relational model to store and manage data.

---

### 6. What are the different types of SQL commands?

<!-- ### Answer -->

> The different types of SQL commands are DDL (Data Definition Language), DML (Data Manipulation Language), DQL (Data Query Language), DCL (Data Control Language), and TCL (Transaction Control Language).

---

### 7. What is DDL?

<!-- ### Answer -->

> DDL (Data Definition Language) is a subset of SQL used to define and modify the structure of database objects such as tables, indexes, and constraints.

---

### 8. What is DML?

<!-- ### Answer -->

> DML (Data Manipulation Language) is a subset of SQL used to retrieve, insert, update, and delete data in the database.

---

### 9. What is DQL?

<!-- ### Answer -->

> DQL (Data Query Language) is a subset of SQL used to retrieve data from the database.
---

### 10. What is DCL?

<!-- ### Answer -->

> DCL (Data Control Language) is a subset of SQL used to control access to data in the database.

---

### 11. What is TCL?

<!-- ### Answer -->

> TCL (Transaction Control Language) is a subset of SQL used to manage transactions in the database.

---

### 12. What is a Table?

<!-- ### Answer -->

> A table is a collection of related data entries that are organized in rows and columns.

---

### 13. What is a Record and Field?

<!-- ### Answer -->

> A record is a row in a table that contains all the information about an entity, while a field is a column in a table that represents a specific attribute of an entity.

---

### 14. What is a Schema?

<!-- ### Answer -->

> A schema is a logical container for database objects such as tables, views, and indexes.
---

### 15. What is a Constraint?

<!-- ### Answer -->

> A constraint is a rule that is applied to a column or a table to enforce data integrity.
---

### 16. What are the different types of SQL constraints?

<!-- ### Answer -->

> The different types of SQL constraints are NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, and CHECK.
---

### 17. What is a Primary Key?

<!-- ### Answer -->

> A primary key is a column or a combination of columns that uniquely identifies each row in a table.
---

### 18. What is a Foreign Key?

<!-- ### Answer -->

> A foreign key is a column or a combination of columns that references the primary key of another table.
---

### 19. What is a Unique Key?

<!-- ### Answer -->

> A unique key is a column or a combination of columns that uniquely identifies each row in a table, but allows NULL values.
---

### 20. What is the difference between Primary Key and Unique Key?

<!-- ### Answer -->

> The main difference between a primary key and a unique key is that a primary key cannot contain NULL values, while a unique key can contain NULL values.

## Part 2: SQL Keys and Constraints

---

### 21. What is a Candidate Key?

<!-- ### Answer -->

> A candidate key is a column or a combination of columns that can uniquely identify each row in a table and does not contain any redundant information.

---

### 22. What is a Super Key?

<!-- ### Answer -->

> A super key is a column or a combination of columns that can uniquely identify each row in a table, but may contain additional attributes that are not necessary for unique identification.

---

### 23. What is an Alternate Key?

<!-- ### Answer -->

> An alternate key is a candidate key that is not chosen as the primary key.
---

### 24. What is a Composite Key?

<!-- ### Answer -->

> A composite key is a combination of two or more columns that uniquely identify each row in a table.

---

### 25. What is a Natural Key?

<!-- ### Answer -->

> A natural key is a column or a combination of columns that has a meaningful value and can be used to uniquely identify each row in a table.

---

### 26. What is a Surrogate Key?

<!-- ### Answer -->

> A surrogate key is a synthetic key that has no business meaning and is used to uniquely identify each row in a table.
---

### 27. What is the difference between Primary Key and Foreign Key?

<!-- ### Answer -->

> A primary key uniquely identifies each record in its own table and must be unique and NOT NULL. A foreign key is a column or set of columns in a child table that references a primary or unique key in another table and enforces relationships between rows.
---

### 28. Can a table have multiple Primary Keys?

<!-- ### Answer -->

> No. A table can have only one primary-key constraint. However, that constraint may be a composite primary key containing multiple columns.
---

### 29. Can a Foreign Key contain NULL values?

<!-- ### Answer -->

> Yes. A foreign key column may contain NULL values when NULL is allowed. A NULL foreign key generally does not create a referential-integrity violation.
---

### 30. What is the difference between UNIQUE and NOT NULL constraints?

<!-- ### Answer -->

> UNIQUE ensures that no two non-NULL values are identical, although multiple NULL values are allowed in many databases. NOT NULL prevents a column from containing NULL. The constraints can be used together.

## Part 3: SQL Joins and Relationships

---

### 31. What is a JOIN in SQL?

<!-- ### Answer -->

> A JOIN combines rows from two or more tables according to a join condition, allowing related data to be retrieved together.
---

### 32. What are the different types of SQL JOINs?

<!-- ### Answer -->

> The common join types are INNER JOIN, LEFT OUTER JOIN, RIGHT OUTER JOIN, FULL OUTER JOIN, CROSS JOIN, and SELF JOIN.
---

### 33. What is an INNER JOIN?

<!-- ### Answer -->

> An INNER JOIN returns only rows for which the join condition is satisfied in both tables.
---

### 34. What is a LEFT JOIN?

<!-- ### Answer -->

> A LEFT JOIN returns every row from the left table and matching rows from the right table. When no match exists, right-table columns contain NULL.
---

### 35. What is a RIGHT JOIN?

<!-- ### Answer -->

> A RIGHT JOIN returns every row from the right table and matching rows from the left table. When no match exists, left-table columns contain NULL.
---

### 36. What is a FULL OUTER JOIN?

<!-- ### Answer -->

> A FULL OUTER JOIN returns matched rows and unmatched rows from both tables. Columns from the unmatched side contain NULL.
---

### 37. What is a CROSS JOIN?

<!-- ### Answer -->

> A CROSS JOIN returns the Cartesian product of both tables: every row in the first table is combined with every row in the second table.
---

### 38. What is a SELF JOIN?

<!-- ### Answer -->

> A SELF JOIN joins a table to itself, usually with table aliases, to compare or relate rows within the same table.
---

### 39. What is the difference between INNER JOIN and LEFT JOIN?

<!-- ### Answer -->

> INNER JOIN excludes rows without a match in both tables. LEFT JOIN preserves every row from the left table and fills unmatched right-table values with NULL.
---

### 40. What is the difference between UNION and JOIN?

<!-- ### Answer -->

> A JOIN combines columns horizontally by matching rows between tables. UNION combines result sets vertically and requires compatible column lists.
---

### 41. What is a One-to-One relationship?

<!-- ### Answer -->

> In a one-to-one relationship, each row in one table corresponds to at most one row in another table. It is often implemented with a foreign key that is also UNIQUE.
---

### 42. What is a One-to-Many relationship?

<!-- ### Answer -->

> In a one-to-many relationship, one row in a parent table can correspond to multiple rows in a child table. It is implemented with a foreign key in the child table.
---

### 43. What is a Many-to-Many relationship?

<!-- ### Answer -->

> In a many-to-many relationship, rows in both tables may have multiple related rows in the other table. It is normally implemented using a junction table containing foreign keys to both tables.
---

### 44. What is a Cartesian Product?

<!-- ### Answer -->

> A Cartesian product is every possible combination of rows from two or more tables. It is produced by CROSS JOIN or by joining tables without a valid join condition.
---

### 45. What happens when we join two tables without a join condition?

<!-- ### Answer -->

> The query creates an implicit Cartesian product. If the tables contain M and N rows, the result contains M × N rows unless a WHERE clause filters them.

## Part 4: SQL Functions and Clauses

---

### 46. What is the difference between WHERE and HAVING?

<!-- ### Answer -->

> WHERE filters individual rows before grouping and aggregation. HAVING filters grouped or aggregated results after GROUP BY.
---

### 47. What is the difference between GROUP BY and ORDER BY?

<!-- ### Answer -->

> GROUP BY combines rows sharing values so aggregate functions can calculate a result per group. ORDER BY controls the display order of the final result.
---

### 48. What is the difference between DISTINCT and GROUP BY?

<!-- ### Answer -->

> DISTINCT removes duplicate rows from a result set. GROUP BY creates one row per group and is primarily used with aggregate functions.
---

### 49. What are Aggregate Functions?

<!-- ### Answer -->

> Aggregate functions operate on a set of rows and return one value. Common examples are COUNT, SUM, AVG, MIN, and MAX.
---

### 50. What are Scalar Functions?

<!-- ### Answer -->

> Scalar functions accept one or more values and return one value for each row. Examples include UPPER, LOWER, ROUND, and ABS.
---

### 51. What is the difference between COUNT(*) and COUNT(column_name)?

<!-- ### Answer -->

> COUNT(*) counts all returned rows, including rows containing NULL values. COUNT(column_name) counts only rows where that column is non-NULL.
---

### 52. What is the difference between COUNT(1) and COUNT(*)?

<!-- ### Answer -->

> COUNT(1) and COUNT(*) generally return the same row count because 1 is a constant non-NULL expression. COUNT(*) is the conventional and clearest form.
---

### 53. What is the purpose of the COALESCE() function?

<!-- ### Answer -->

> COALESCE returns the first non-NULL value in its argument list and is commonly used to provide a default for missing data.
---

### 54. What is the difference between NULL and Zero?

<!-- ### Answer -->

> NULL means unknown or missing; zero is a known numeric value. NULL is not equal to 0 and requires special handling in comparisons and aggregates.
---

### 55. What is the difference between IS NULL and = NULL?

<!-- ### Answer -->

> IS NULL correctly tests whether a value is NULL. = NULL does not perform a normal comparison because NULL represents an unknown value.
---

### 56. What is the purpose of the CASE statement?

<!-- ### Answer -->

> CASE provides conditional logic in SQL and returns a value based on WHEN conditions. It can be used to classify, transform, or replace values.
---

### 57. What is the difference between CHAR and VARCHAR?

<!-- ### Answer -->

> CHAR is fixed-length and pads shorter values in some database implementations. VARCHAR is variable-length and stores the supplied characters subject to a maximum length.
---

### 58. What is the difference between DELETE, TRUNCATE, and DROP?

<!-- ### Answer -->

> DELETE removes selected or all rows while preserving the table and is usually logged and transactional. TRUNCATE removes all rows and may reset storage or identity behavior. DROP removes the entire table and its structure.
---

### 59. What is the difference between IN and EXISTS?

<!-- ### Answer -->

> IN compares a value against a list or subquery result set. EXISTS checks whether a subquery returns at least one row and is commonly used for existence checks.
---

### 60. What is the difference between BETWEEN and IN?

<!-- ### Answer -->

> BETWEEN tests whether a value falls within an inclusive range. IN tests whether a value matches any value in a list or subquery.

## Part 5: Subqueries and Advanced SQL

---

### 61. What is a Subquery?

<!-- ### Answer -->

> A subquery is a SELECT query nested inside another SQL statement. It can supply values or rows to WHERE, FROM, SELECT, HAVING, or DML clauses.
---

### 62. What are the different types of Subqueries?

<!-- ### Answer -->

> Subqueries can be scalar (one value), row or table (multiple rows), nested, and correlated (dependent on the outer query). They may also be classified by where they appear in a statement.
---

### 63. What is a Correlated Subquery?

<!-- ### Answer -->

> A correlated subquery references one or more columns from the outer query and is evaluated relative to outer rows.
---

### 64. What is the difference between Correlated and Non-Correlated Subqueries?

<!-- ### Answer -->

> A non-correlated subquery can run independently and is usually evaluated once. A correlated subquery depends on the outer query and may be evaluated for multiple outer rows.
---

### 65. What is a CTE?

<!-- ### Answer -->

> A Common Table Expression (CTE) is a temporary named result set declared with WITH and used within the following SQL statement.
---

### 66. What is the difference between CTE and Subquery?

<!-- ### Answer -->

> A CTE is named and declared before the main statement, which improves readability and can allow reuse within that statement. A subquery is an inline nested query and can be deeply nested.
---

### 67. What is a Recursive CTE?

<!-- ### Answer -->

> A recursive CTE references itself and contains an anchor member, a recursive member, and a termination condition. It is useful for hierarchical data and sequences.
---

### 68. What is a View?

<!-- ### Answer -->

> A view is a saved SQL query that presents one or more underlying tables as a virtual table. It can simplify queries and restrict exposed columns.
---

### 69. What is the difference between View and Table?

<!-- ### Answer -->

> A table stores data physically or logically in database storage. A standard view stores a query definition and returns current data from the base tables when queried.
---

### 70. What is a Materialized View?

<!-- ### Answer -->

> A materialized view physically stores the result set of a query. It may require scheduled or triggered refreshes to remain synchronized with base tables.
---

### 71. What is the difference between View and Materialized View?

<!-- ### Answer -->

> A standard view reads underlying data when queried and only stores a definition. A materialized view stores computed results, which generally speed reads but require refreshes.
---

### 72. What is a Temporary Table?

<!-- ### Answer -->

> A temporary table is a session-, connection-, or transaction-scoped object used to hold intermediate results. Its exact lifetime rules vary by database engine.
---

### 73. What is the difference between Temporary Table and CTE?

<!-- ### Answer -->

> A temporary table is a physical object that can persist within its configured scope and may be indexed. A CTE is scoped to one SQL statement and is a named result set, not a separately persistent table.
---

### 74. What is a Window Function?

<!-- ### Answer -->

> A window function calculates across related rows while retaining individual result rows. It uses OVER with optional PARTITION BY and ORDER BY clauses.
---

### 75. What is the difference between Aggregate and Window Functions?

<!-- ### Answer -->

> A regular aggregate with GROUP BY reduces rows to one result per group. A window function calculates a value over a window while preserving every input row in the result.

## Part 6: Indexing and Query Optimization

---

### 76. What is an Index in SQL?

<!-- ### Answer -->

> An index is an auxiliary data structure that helps a database find and access rows without scanning every table row.
---

### 77. Why do we use Indexes?

<!-- ### Answer -->

> Indexes speed filtering, joins, sorting, grouping, and uniqueness checks. They add storage and maintenance overhead, especially for frequent writes.
---

### 78. What are the different types of Indexes?

<!-- ### Answer -->

> Common types include clustered, non-clustered, unique, composite, covering, and partial or filtered indexes. Available types vary by database engine.
---

### 79. What is a Clustered Index?

<!-- ### Answer -->

> A clustered index determines the storage order of table rows according to its key. A table generally has only one clustered index.
---

### 80. What is a Non-Clustered Index?

<!-- ### Answer -->

> A non-clustered index is a separate structure containing index keys and references to table rows. A table can usually have multiple non-clustered indexes.
---

### 81. What is the difference between Clustered and Non-Clustered Indexes?

<!-- ### Answer -->

> A clustered index determines the row organization of the table. A non-clustered index stores a separate key structure that points back to the clustered key or row location.
---

### 82. What is a Composite Index?

<!-- ### Answer -->

> A composite index contains two or more columns in a defined key order. It is most effective when predicates and sorts follow the leading-column order.
---

### 83. What is a Unique Index?

<!-- ### Answer -->

> A unique index prevents duplicate key values in its indexed columns. It also accelerates lookups on that key.
---

### 84. What is Index Scanning?

<!-- ### Answer -->

> An index scan reads part or all of an index sequentially to locate matching rows or satisfy a query. It is useful when many rows may match or the result needs most of the index.
---

### 85. What is Index Seeking?

<!-- ### Answer -->

> An index seek uses the index structure to jump directly to rows matching search predicates. It is generally efficient for selective lookups.
---

### 86. What is a Full Table Scan?

<!-- ### Answer -->

> A full table scan reads all rows in a table. It may be appropriate for large result sets or missing indexes but can be expensive for highly selective searches.
---

### 87. What is Query Optimization?

<!-- ### Answer -->

> Query optimization selects or generates an efficient execution plan by considering indexes, statistics, table sizes, join order, and estimated costs.
---

### 88. What is an Execution Plan?

<!-- ### Answer -->

> An execution plan is the set of operations a database engine chooses or estimates for executing a query, such as scans, seeks, joins, sorts, and aggregations.
---

### 89. What is Query Cost?

<!-- ### Answer -->

> Query cost is the optimizer's estimated resource usage or relative effort for a plan, not a guarantee of execution time. It considers engine-specific I/O, CPU, memory, and row estimates.
---

### 90. How do Indexes affect INSERT, UPDATE, and DELETE operations?

<!-- ### Answer -->

> Indexes add maintenance work to writes because affected keys must be updated in every relevant index. This can reduce write speed and increase storage, while retaining read benefits.

## Part 7: Transactions and Database Concepts

---

### 91. What is a Transaction?

<!-- ### Answer -->

> A transaction is a logical unit of work containing one or more SQL statements that execute as an all-or-nothing change. It can be committed or rolled back.
---

### 92. What are ACID properties?

<!-- ### Answer -->

> ACID describes transaction guarantees: Atomicity makes changes all-or-nothing, Consistency preserves database rules, Isolation separates concurrent transaction effects, and Durability retains committed changes after failures.
---

### 93. What is COMMIT?

<!-- ### Answer -->

> COMMIT makes all changes in the current transaction permanent and visible according to the database's concurrency and isolation rules.
---

### 94. What is ROLLBACK?

<!-- ### Answer -->

> ROLLBACK reverses changes made in the current transaction and restores the pre-transaction state.
---

### 95. What is SAVEPOINT?

<!-- ### Answer -->

> A SAVEPOINT marks a position inside a transaction so later work can be rolled back to that point without ending the entire transaction.
---

### 96. What is Database Normalization?

<!-- ### Answer -->

> Normalization organizes tables and relationships to reduce redundancy and prevent anomalous inserts, updates, and deletes by applying normal forms.
---

### 97. What are 1NF, 2NF, and 3NF?

<!-- ### Answer -->

> 1NF requires atomic column values and no repeating groups. 2NF requires 1NF and removes partial dependencies on a composite key. 3NF requires 2NF and removes transitive dependencies between non-key attributes.
---

### 98. What is Denormalization?

<!-- ### Answer -->

> Denormalization intentionally introduces controlled redundancy or precomputed data to improve read performance or simplify reporting. It increases write complexity and consistency risk.
---

### 99. What is Deadlock?

<!-- ### Answer -->

> A deadlock occurs when two or more transactions wait for locks held by each other. The database usually detects it and rolls back or terminates one transaction.
---

### 100. What are Isolation Levels in SQL?

<!-- ### Answer -->

> Isolation levels define how concurrent transactions observe one another. Common levels are Read Uncommitted, Read Committed, Repeatable Read, and Serializable. Higher levels provide stronger consistency but may reduce concurrency or require more locking and version-management work.
