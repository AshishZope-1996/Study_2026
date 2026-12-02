# SQL Interview Preparation

*By Ashish Zope · The Data Engineer*  
Instagram: @decode.dataengineer  
LinkedIn: [Ashish Zope](https://www.linkedin.com/in/ashish-zope-627628169/)

> A practical, PostgreSQL-first handbook for SQL interviews. Examples use PostgreSQL 16-compatible syntax unless a database-specific variation is identified. Sample outputs are illustrative and omit columns when that makes a result easier to read.

## Table of Contents

- [How to use this handbook](#how-to-use-this-handbook)
- [Shared practice schema and sample data](#shared-practice-schema-and-sample-data)
- [Practice schema reference](#practice-schema-reference)
- [1. Introduction to SQL](#1-introduction-to-sql)
- [2. SQL Fundamentals](#2-sql-fundamentals)
- [3. Database Concepts](#3-database-concepts)
- [4. SQL Data Types](#4-sql-data-types)
- [5. SQL Commands](#5-sql-commands-ddl-dml-dql-dcl-tcl)
- [6. Constraints in SQL](#6-constraints-in-sql)
- [7. Primary Key and Foreign Key](#7-primary-key-and-foreign-key)
- [8. SQL Operators](#8-sql-operators)
- [9. SQL Functions](#9-sql-functions)
- [10. Aggregate Functions](#10-aggregate-functions)
- [11. String Functions](#11-string-functions)
- [12. Date and Time Functions](#12-date-and-time-functions)
- [13. Joins in SQL](#13-joins-in-sql)
- [14. Subqueries](#14-subqueries)
- [15. Common Table Expressions](#15-common-table-expressions-cte)
- [16. Views](#16-views)
- [17. Indexes](#17-indexes)
- [18. Stored Procedures](#18-stored-procedures)
- [19. Functions in SQL](#19-functions-in-sql)
- [20. Triggers](#20-triggers)
- [21. Window Functions](#21-window-functions)
- [22. Ranking Functions](#22-ranking-functions)
- [23. CASE Statements](#23-case-statements)
- [24. GROUP BY and HAVING](#24-group-by-and-having)
- [25. UNION and UNION ALL](#25-union-and-union-all)
- [26. DELETE, TRUNCATE, and DROP](#26-delete-truncate-and-drop)
- [27. Normalization and Denormalization](#27-normalization-and-denormalization)
- [28. Transactions and ACID Properties](#28-transactions-and-acid-properties)
- [29. Query Optimization](#29-query-optimization)
- [30. SQL Performance Tuning](#30-sql-performance-tuning)
- [31. Temporary Tables](#31-temporary-tables)
- [32. Recursive CTE](#32-recursive-cte)
- [33. EXISTS and NOT EXISTS](#33-exists-and-not-exists)
- [34. IN and NOT IN](#34-in-and-not-in)
- [35. NULL Handling](#35-null-handling)
- [36. SQL Security and Permissions](#36-sql-security-and-permissions)
- [37. Real-World SQL Scenarios](#37-real-world-sql-scenarios)
- [38. SQL Coding Interview Questions](#38-sql-coding-interview-questions)
- [39. Advanced SQL Interview Questions](#39-advanced-sql-interview-questions)
- [40. Frequently Asked SQL Interview Questions](#40-frequently-asked-sql-interview-questions)
- [Top 50 Most Frequently Asked SQL Interview Questions](#top-50-most-frequently-asked-sql-interview-questions)
- [Top 25 SQL Query-Based Interview Questions](#top-25-sql-query-based-interview-questions)
- [Top 20 Advanced SQL Interview Questions](#top-20-advanced-sql-interview-questions)
- [SQL Interview Preparation Checklist](#sql-interview-preparation-checklist)
- [Important SQL Syntax Cheat Sheet](#important-sql-syntax-cheat-sheet)
- [Final Interview Preparation Tips](#final-interview-preparation-tips)
- [About the author](#about-the-author)

## How to use this handbook

Read sections 1–37 for core concepts, then solve the 18 complete coding exercises in section 38 without looking at the solutions. Use the final question lists as revision prompts. Unless stated otherwise, examples assume a single PostgreSQL database and the shared schema below. Query results can have a different row order unless an `ORDER BY` is specified.

## Shared practice schema and sample data

The exercises use this compact, internally consistent PostgreSQL dataset. `Employee.ManagerID` is a self-reference; a null manager identifies the CEO. This setup is illustrative—production systems should use appropriate constraints, indexes, and data types for their workload.

```sql
CREATE TABLE Department (
    DepartmentID   integer PRIMARY KEY,
    DepartmentName text NOT NULL UNIQUE
);

CREATE TABLE Employee (
    EmployeeID   integer PRIMARY KEY,
    FirstName    text NOT NULL,
    LastName     text NOT NULL,
    Salary       numeric(10, 2) NOT NULL CHECK (Salary >= 0),
    DepartmentID integer REFERENCES Department(DepartmentID),
    ManagerID    integer REFERENCES Employee(EmployeeID),
    JoiningDate  date NOT NULL
);

CREATE TABLE Customer (
    CustomerID   integer PRIMARY KEY,
    CustomerName text NOT NULL,
    City         text
);

CREATE TABLE Orders (
    OrderID    integer PRIMARY KEY,
    CustomerID integer NOT NULL REFERENCES Customer(CustomerID),
    OrderDate  date NOT NULL,
    Amount     numeric(10, 2) NOT NULL CHECK (Amount >= 0)
);

CREATE TABLE Product (
    ProductID   integer PRIMARY KEY,
    ProductName text NOT NULL,
    UnitPrice   numeric(10, 2) NOT NULL CHECK (UnitPrice >= 0)
);

CREATE TABLE Sales (
    SaleID    integer PRIMARY KEY,
    ProductID integer NOT NULL REFERENCES Product(ProductID),
    SaleDate  date NOT NULL,
    Quantity  integer NOT NULL CHECK (Quantity > 0),
    UnitPrice numeric(10, 2) NOT NULL CHECK (UnitPrice >= 0)
);

CREATE TABLE Student (
    StudentID   integer PRIMARY KEY,
    StudentName text NOT NULL,
    Score       numeric(5, 2) CHECK (Score BETWEEN 0 AND 100)
);

INSERT INTO Department VALUES
    (10, 'Engineering'), (20, 'Sales'), (30, 'HR');

INSERT INTO Employee VALUES
    (1, 'Ava',   'Patel',  150000, 10, NULL, '2018-01-15'),
    (2, 'Noah',  'Kim',    120000, 10, 1,    '2020-03-10'),
    (3, 'Mia',   'Chen',   120000, 10, 1,    '2021-06-01'),
    (4, 'Liam',  'Singh',   90000, 20, 1,    '2022-02-14'),
    (5, 'Emma',  'Garcia',  85000, 20, 4,    '2023-08-21'),
    (6, 'Ethan', 'Brown',   70000, 30, 1,    '2024-01-08'),
    (7, 'Zoe',   'Wilson',  60000, 30, 6,    '2025-11-15'),
    (8, 'Omar',  'Khan',    90000, 20, 4,    '2024-12-01');

INSERT INTO Customer VALUES
    (101, 'Northwind Cafe', 'Pune'),
    (102, 'Bluebird Books', 'Mumbai'),
    (103, 'Cedar Studio',   'Pune'),
    (104, 'Delta Works',    NULL);

INSERT INTO Orders VALUES
    (1001, 101, '2025-01-05', 250.00),
    (1002, 101, '2025-02-10', 300.00),
    (1003, 102, '2025-02-12', 125.00),
    (1004, 101, '2025-02-20',  50.00),
    (1005, 103, '2025-03-01', 400.00);

INSERT INTO Product VALUES
    (1, 'Keyboard', 80.00), (2, 'Mouse', 25.00), (3, 'Monitor', 240.00);

INSERT INTO Sales VALUES
    (1, 1, '2025-01-04', 2, 80.00),
    (2, 2, '2025-01-10', 3, 25.00),
    (3, 3, '2025-02-02', 1, 240.00),
    (4, 1, '2025-02-18', 1, 80.00),
    (5, 2, '2025-03-03', 4, 25.00);

INSERT INTO Student VALUES
    (1, 'Aria', 92.00), (2, 'Ben', 78.50), (3, 'Cal', NULL);
```

In examples that depend on the current date, substitute a fixed date in tests to make results deterministic.

### Practice schema reference

The sample model is intentionally small enough to understand at a glance while still supporting joins, self-references, aggregation, and time-based analysis.

| Table | Row grain | Primary key | Relationships | Purpose |
|---|---|---|---|---|
| `Department` | One row per department | `DepartmentID` | Parent of `Employee` | Department lookup and grouping |
| `Employee` | One row per employee | `EmployeeID` | `DepartmentID` → `Department`; `ManagerID` → `Employee` | Employee, salary, and reporting hierarchy |
| `Customer` | One row per customer | `CustomerID` | Parent of `Orders` | Customer profile |
| `Orders` | One row per customer order | `OrderID` | `CustomerID` → `Customer` | Order date and order amount |
| `Product` | One row per product | `ProductID` | Parent of `Sales` | Product catalogue |
| `Sales` | One row per product sale line | `SaleID` | `ProductID` → `Product` | Quantity and sale-price facts |
| `Student` | One row per student | `StudentID` | None | Nullable-score examples |

#### Column dictionary

| Table | Column | PostgreSQL type | Rule | Meaning |
|---|---|---|---|---|
| `Department` | `DepartmentID` | `integer` | Primary key | Stable department identifier |
| `Department` | `DepartmentName` | `text` | Required, unique | Department display name |
| `Employee` | `EmployeeID` | `integer` | Primary key | Stable employee identifier |
| `Employee` | `FirstName` | `text` | Required | Employee given name |
| `Employee` | `LastName` | `text` | Required | Employee family name |
| `Employee` | `Salary` | `numeric(10,2)` | Required, non-negative | Current annual salary |
| `Employee` | `DepartmentID` | `integer` | Nullable foreign key | Employee's department |
| `Employee` | `ManagerID` | `integer` | Nullable self-reference | Employee's direct manager; null denotes the top-level employee in this sample |
| `Employee` | `JoiningDate` | `date` | Required | Employee start date |
| `Customer` | `CustomerID` | `integer` | Primary key | Stable customer identifier |
| `Customer` | `CustomerName` | `text` | Required | Customer or organization name |
| `Customer` | `City` | `text` | Nullable | Customer city when known |
| `Orders` | `OrderID` | `integer` | Primary key | Stable order identifier |
| `Orders` | `CustomerID` | `integer` | Required foreign key | Customer placing the order |
| `Orders` | `OrderDate` | `date` | Required | Order business date |
| `Orders` | `Amount` | `numeric(10,2)` | Required, non-negative | Order total in the example currency |
| `Product` | `ProductID` | `integer` | Primary key | Stable product identifier |
| `Product` | `ProductName` | `text` | Required | Product name |
| `Product` | `UnitPrice` | `numeric(10,2)` | Required, non-negative | Current catalogue price |
| `Sales` | `SaleID` | `integer` | Primary key | Stable sale-line identifier |
| `Sales` | `ProductID` | `integer` | Required foreign key | Product sold |
| `Sales` | `SaleDate` | `date` | Required | Sale business date |
| `Sales` | `Quantity` | `integer` | Required, greater than zero | Units sold |
| `Sales` | `UnitPrice` | `numeric(10,2)` | Required, non-negative | Unit price captured for this sale |
| `Student` | `StudentID` | `integer` | Primary key | Stable student identifier |
| `Student` | `StudentName` | `text` | Required | Student name |
| `Student` | `Score` | `numeric(5,2)` | Nullable, between 0 and 100 when present | Example assessment score |

> **Modeling note:** `Sales.UnitPrice` is stored on the sale row as a historical price snapshot; it should not be replaced with the current `Product.UnitPrice` when calculating past revenue.

## 1. Introduction to SQL

### Question 1: What is SQL?
**Answer:**

SQL (Structured Query Language) is the standard language used to define, query, manipulate, and control data in relational database systems. It is declarative: you state the result you need, and the database optimizer chooses an execution plan.

**Syntax:**

```sql
SELECT column_name
FROM table_name
WHERE condition;
```

**Example:**

```sql
SELECT FirstName, Salary
FROM Employee
WHERE Salary > 100000;
```

**Output:**

| FirstName | Salary |
|---|---:|
| Ava | 150000.00 |
| Noah | 120000.00 |
| Mia | 120000.00 |

**Explanation:**

The query requests two columns from `Employee`, then filters rows to salaries above 100,000. The database decides how to read the table and return matching rows.

**Interview Tip:**

Distinguish SQL (the language) from PostgreSQL, SQL Server, MySQL, and Oracle (database products that implement SQL with dialect differences).

## 2. SQL Fundamentals

### Question 2: What are rows, columns, tables, and schemas?
**Answer:**

A table stores records in rows and attributes in columns. A schema is a named namespace that organizes database objects such as tables, views, and functions. A row is a logical record; a column has a defined type and meaning.

**Syntax:**

```sql
SELECT column_a, column_b
FROM schema_name.table_name;
```

**Example:**

```sql
SELECT EmployeeID, FirstName
FROM public.Employee;
```

**Output:**

| EmployeeID | FirstName |
|---:|---|
| 1 | Ava |
| 2 | Noah |
| … | … |

**Explanation:**

`public` is the schema qualifier and `Employee` is the relation. The result is a two-column row set, not necessarily stored as a new table.

**Interview Tip:**

Relational results are unordered sets unless the query explicitly uses `ORDER BY`.

## 3. Database Concepts

### Question 3: What is a relational database, and what is a relation?
**Answer:**

A relational database organizes data into relations (commonly implemented as tables) and connects them through keys. Relations have attributes and tuples; constraints enforce valid relationships and values.

**Syntax:**

```sql
CREATE TABLE example (
    id integer PRIMARY KEY,
    label text NOT NULL
);
```

**Example:**

`Employee.DepartmentID` references `Department.DepartmentID`, making the department relationship explicit.

**Output:**

Not applicable; this is a data-model definition.

**Explanation:**

The key identifies a department, while the foreign key records which department an employee belongs to. Referential integrity prevents references to nonexistent departments.

**Interview Tip:**

The relational model is about logical structure and constraints; the physical storage layout is implementation-specific.

## 4. SQL Data Types

### Question 4: How do you choose SQL data types?
**Answer:**

Choose a type that accurately represents the domain, supports required operations, and avoids unnecessary storage or precision loss. Use `integer` for whole counts, `numeric(p,s)` for exact decimal values such as money, `date` for calendar dates, and `timestamp with time zone` (`timestamptz`) for instants.

**Syntax:**

```sql
CREATE TABLE Invoice (
    InvoiceID integer PRIMARY KEY,
    Total numeric(12, 2) NOT NULL,
    CreatedAt timestamptz NOT NULL
);
```

**Example:**

`numeric(10,2)` stores values with up to 10 total digits and 2 fractional digits, such as `12345678.90`.

**Output:**

Not applicable; type selection affects validation and storage.

**Explanation:**

Exact numeric types avoid binary floating-point rounding surprises in financial calculations. A timestamp with time zone is normalized as an instant; display depends on the session time zone.

**Interview Tip:**

PostgreSQL `varchar(n)` enforces a maximum length, but an unconstrained `text` column is often simpler when no business limit exists. SQL Server uses `datetime2`; MySQL has `DATETIME`/`TIMESTAMP`; Oracle commonly uses `NUMBER` and `TIMESTAMP`.

## 5. SQL Commands (DDL, DML, DQL, DCL, TCL)

### Question 5: What are DDL, DML, DQL, DCL, and TCL?
**Answer:**

DDL defines objects (`CREATE`, `ALTER`, `DROP`); DML changes rows (`INSERT`, `UPDATE`, `DELETE`); DQL retrieves rows (`SELECT`); DCL manages privileges (`GRANT`, `REVOKE`); and TCL controls transactions (`BEGIN`, `COMMIT`, `ROLLBACK`). These labels are teaching categories, not a strict universal classification.

**Syntax:**

```sql
CREATE TABLE Example (id integer);
INSERT INTO Example VALUES (1);
SELECT * FROM Example;
BEGIN;
UPDATE Example SET id = 2 WHERE id = 1;
ROLLBACK;
```

**Example:**

The transaction changes the row and then rolls back the change.

**Output:**

After rollback, the stored value remains `1`.

**Explanation:**

The first statements define and populate an object. The transaction groups the update so it can be committed or undone as a unit.

**Interview Tip:**

Do not claim every DDL statement behaves identically across engines. PostgreSQL supports transactional DDL for many commands; some operations and other database engines have different transaction behavior.

## 6. Constraints in SQL

### Question 6: What are SQL constraints?
**Answer:**

Constraints are rules enforced by the database to keep data valid. Common constraints are `NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY`, and `FOREIGN KEY`. They protect data regardless of which application writes it.

**Syntax:**

```sql
CREATE TABLE Staff (
    StaffID integer PRIMARY KEY,
    Email text UNIQUE NOT NULL,
    Salary numeric CHECK (Salary >= 0)
);
```

**Example:**

An insert with a negative salary violates the `CHECK` constraint and is rejected.

**Output:**

The database reports a check-constraint violation; no invalid row is inserted.

**Explanation:**

The constraint is evaluated as part of the write. A `CHECK` expression that evaluates to `UNKNOWN` because of `NULL` does not by itself reject the row, so pair it with `NOT NULL` when nulls are forbidden.

**Interview Tip:**

Prefer database-enforced integrity constraints over relying only on application validation.

## 7. Primary Key and Foreign Key

### Question 7: What are primary and foreign keys?
**Answer:**

A primary key uniquely identifies each row and cannot be null. A foreign key requires referencing values to match a candidate key in the parent table (subject to nullability and referential-action rules). A primary key may be composite.

**Syntax:**

```sql
CREATE TABLE Child (
    ChildID integer PRIMARY KEY,
    ParentID integer REFERENCES Parent(ParentID)
);
```

**Example:**

`Employee.EmployeeID` is the primary key; `DepartmentID` references a department.

**Output:**

An employee cannot be inserted with a non-null `DepartmentID` absent from `Department`.

**Explanation:**

The primary key identifies an employee row. The foreign key enforces the relationship to the department parent row.

**Interview Tip:**

A foreign key does not automatically create an index on the referencing column in PostgreSQL. Add one when joins or parent deletes/updates need it.

## 8. SQL Operators

### Question 8: Which SQL operators are commonly used?
**Answer:**

Comparison operators (`=`, `<>`, `<`, `>=`), logical operators (`AND`, `OR`, `NOT`), arithmetic operators (`+`, `-`, `*`, `/`), and predicates such as `BETWEEN`, `LIKE`, `IN`, and `IS NULL` are common. SQL uses three-valued logic: true, false, and unknown.

**Syntax:**

```sql
SELECT ...
FROM ...
WHERE condition_a AND condition_b;
```

**Example:**

```sql
SELECT EmployeeID
FROM Employee
WHERE Salary BETWEEN 80000 AND 120000
  AND DepartmentID IN (10, 20);
```

**Output:**

Employee IDs: `2, 3, 4, 5, 8`.

**Explanation:**

`BETWEEN` includes both boundaries. `IN` tests membership in the supplied set, and `AND` requires both predicates to be true.

**Interview Tip:**

Use parentheses when combining `AND` and `OR`; `AND` has higher precedence than `OR`.

## 9. SQL Functions

### Question 9: What is the difference between scalar and aggregate functions?
**Answer:**

Scalar functions return a value for each input row, such as `LOWER(name)` or `ROUND(amount, 2)`. Aggregate functions summarize multiple rows into one result per group, such as `SUM(amount)` or `COUNT(*)`.

**Syntax:**

```sql
SELECT scalar_function(column), aggregate_function(column)
FROM table_name
GROUP BY scalar_function(column);
```

**Example:**

```sql
SELECT lower(DepartmentName), count(*)
FROM Department d
JOIN Employee e USING (DepartmentID)
GROUP BY lower(DepartmentName);
```

**Output:**

| lower | count |
|---|---:|
| engineering | 3 |
| sales | 3 |
| hr | 2 |

**Explanation:**

`lower` transforms values and the aggregate counts matching employee rows per transformed department name.

**Interview Tip:**

Function names and behavior can vary by engine. Check null behavior, collation, and return type as well as spelling.

## 10. Aggregate Functions

### Question 10: How do aggregate functions treat NULL?
**Answer:**

Most aggregates ignore null input values. `COUNT(*)` counts rows, while `COUNT(expression)` counts rows where the expression is not null. `SUM`, `AVG`, `MIN`, and `MAX` return null when there are no non-null input values.

**Syntax:**

```sql
SELECT count(*) AS rows,
       count(Score) AS scored_students,
       avg(Score) AS average_score
FROM Student;
```

**Example:**

The sample has three students and two non-null scores.

**Output:**

| rows | scored_students | average_score |
|---:|---:|---:|
| 3 | 2 | 85.25 |

**Explanation:**

The null score is included by `COUNT(*)` but excluded by `COUNT(Score)` and `AVG(Score)`.

**Interview Tip:**

`COUNT(DISTINCT expression)` counts unique non-null values, not rows.

## 11. String Functions

### Question 11: Which string functions are useful in PostgreSQL?
**Answer:**

Common functions include `concat`, `concat_ws`, `lower`, `upper`, `length`, `substring`, `trim`, and `replace`. PostgreSQL also supports pattern matching using `LIKE` and regular expressions using operators such as `~`.

**Syntax:**

```sql
SELECT lower(trim(value)), length(value), substring(value FROM 1 FOR 3);
```

**Example:**

```sql
SELECT concat_ws(' ', FirstName, LastName) AS full_name
FROM Employee
WHERE EmployeeID = 1;
```

**Output:**

| full_name |
|---|
| Ava Patel |

**Explanation:**

`concat_ws` joins non-null arguments using the first argument as a separator.

**Interview Tip:**

`||` concatenation with a null operand yields null in PostgreSQL, while `concat` ignores null arguments. Be explicit about desired null behavior.

## 12. Date and Time Functions

### Question 12: How do you query date and time values safely?
**Answer:**

Use typed date/time values and half-open ranges: include the start, exclude the next boundary. PostgreSQL provides `CURRENT_DATE`, `now()`, `date_trunc`, interval arithmetic, and `AT TIME ZONE`.

**Syntax:**

```sql
WHERE event_time >= start_time
  AND event_time < end_time
```

**Example:**

```sql
SELECT OrderID
FROM Orders
WHERE OrderDate >= DATE '2025-02-01'
  AND OrderDate <  DATE '2025-03-01';
```

**Output:**

Order IDs: `1002, 1003, 1004`.

**Explanation:**

The half-open interval includes all of February and avoids assumptions about timestamp precision at the last instant of the month.

**Interview Tip:**

Avoid applying a function to an indexed timestamp in the filter when a range predicate can express the same condition.

## 13. Joins in SQL

### Question 13: What are the main join types?
**Answer:**

`INNER JOIN` returns matching rows. `LEFT JOIN` preserves all left-side rows and fills unmatched right-side columns with null. `RIGHT JOIN` is the converse; `FULL OUTER JOIN` preserves unmatched rows from both sides. `CROSS JOIN` returns combinations, and a self-join relates rows in one table.

**Syntax:**

```sql
SELECT e.EmployeeID, d.DepartmentName
FROM Employee e
LEFT JOIN Department d
  ON d.DepartmentID = e.DepartmentID;
```

**Example:**

The query lists each employee with the matching department name.

**Output:**

| EmployeeID | DepartmentName |
|---:|---|
| 1 | Engineering |
| 4 | Sales |
| 6 | HR |

**Explanation:**

The join predicate matches foreign-key values to department keys. A left join would still show an employee with a null department if the relationship were optional or missing.

**Interview Tip:**

A filter on the right table in `WHERE` can turn a left join into effective inner-join behavior. Put match restrictions in `ON` when unmatched left rows must remain.

## 14. Subqueries

### Question 14: What is a subquery, and when is it correlated?
**Answer:**

A subquery is a query nested inside another SQL statement. A correlated subquery references a value from the outer query and is logically evaluated for each outer row, though the optimizer may transform it.

**Syntax:**

```sql
SELECT ...
FROM outer_table o
WHERE o.value > (SELECT avg(i.value) FROM inner_table i);
```

**Example:**

```sql
SELECT e.EmployeeID
FROM Employee e
WHERE e.Salary > (
    SELECT avg(e2.Salary)
    FROM Employee e2
    WHERE e2.DepartmentID = e.DepartmentID
);
```

**Output:**

Employee IDs: `1, 4, 6`.

**Explanation:**

For each employee, the inner query calculates the average for that employee's department; the outer predicate retains above-average earners.

**Interview Tip:**

Compare a correlated subquery with a window-function or join formulation for readability and plan quality rather than assuming one is always faster.

## 15. Common Table Expressions (CTE)

### Question 15: What is a CTE?
**Answer:**

A common table expression is a named query scoped to one statement. It improves organization, supports reuse within the statement, and can be recursive. In PostgreSQL, a non-recursive CTE may be inlined by the planner; `MATERIALIZED` and `NOT MATERIALIZED` can influence that behavior when appropriate.

**Syntax:**

```sql
WITH cte_name AS (
    SELECT ...
)
SELECT ...
FROM cte_name;
```

**Example:**

```sql
WITH department_average AS (
    SELECT DepartmentID, avg(Salary) AS avg_salary
    FROM Employee
    GROUP BY DepartmentID
)
SELECT e.EmployeeID
FROM Employee e
JOIN department_average a USING (DepartmentID)
WHERE e.Salary > a.avg_salary;
```

**Output:**

Employee IDs: `1, 4, 6`.

**Explanation:**

The CTE calculates one average per department. The outer query joins that result to employees and filters above-average salaries.

**Interview Tip:**

A CTE is not automatically a temporary table or a performance optimization; its execution behavior depends on the engine and query.

## 16. Views

### Question 16: What is a view, and how is it different from a materialized view?
**Answer:**

A regular view stores a query definition and generally computes results when queried. A materialized view stores a snapshot of query results and must be refreshed to reflect source changes. PostgreSQL supports both.

**Syntax:**

```sql
CREATE VIEW employee_directory AS
SELECT EmployeeID, FirstName, LastName, DepartmentID
FROM Employee;
```

**Example:**

```sql
SELECT * FROM employee_directory WHERE DepartmentID = 10;
```

**Output:**

The directory rows for employees in department 10.

**Explanation:**

The view presents a reusable logical interface over the base table. A materialized view can accelerate reads but introduces refresh and freshness considerations.

**Interview Tip:**

A view is not inherently a security boundary; carefully control underlying privileges and use security options where needed.

## 17. Indexes

### Question 17: What is an index, and what are its trade-offs?
**Answer:**

An index is an auxiliary structure that can help locate rows or satisfy ordering without scanning every table row. It costs storage and adds work to inserts, updates, deletes, vacuuming, and maintenance. PostgreSQL's default index type is B-tree; it also supports types such as GIN, GiST, BRIN, and hash.

**Syntax:**

```sql
CREATE INDEX employee_department_salary_idx
    ON Employee (DepartmentID, Salary DESC);
```

**Example:**

This index may help queries that filter by department and then order or range-filter by salary.

**Output:**

No query output; an index is created.

**Explanation:**

The leading column matters for many multicolumn B-tree access patterns. The planner uses an index only when its estimated cost is favorable.

**Interview Tip:**

Validate with `EXPLAIN (ANALYZE, BUFFERS)` on representative data. Do not add indexes blindly; a sequential scan can be optimal for small tables or low-selectivity predicates.

## 18. Stored Procedures

### Question 18: What is a stored procedure?
**Answer:**

A stored procedure is a database-side routine invoked with `CALL` in PostgreSQL. It can encapsulate operations and, depending on context and engine, transaction control. PostgreSQL procedures are created with `CREATE PROCEDURE`.

**Syntax:**

```sql
CREATE PROCEDURE procedure_name(parameter_name type)
LANGUAGE plpgsql
AS $$
BEGIN
    -- statements
END;
$$;
CALL procedure_name(value);
```

**Example:**

```sql
CREATE PROCEDURE raise_salary(p_employee_id integer, p_amount numeric)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE Employee
    SET Salary = Salary + p_amount
    WHERE EmployeeID = p_employee_id;
END;
$$;
```

**Output:**

`CALL raise_salary(2, 1000)` updates employee 2 if present.

**Explanation:**

The procedure accepts typed arguments and performs a parameterized update inside the database.

**Interview Tip:**

Use `CALL` for procedures; PostgreSQL functions are invoked in expressions or `SELECT`. Other engines use different routine syntax.

## 19. Functions in SQL

### Question 19: How does a PostgreSQL function differ from a procedure?
**Answer:**

A PostgreSQL function returns a value or set of rows and can be used in SQL expressions or `FROM`. A procedure is invoked using `CALL` and does not return a value in the same expression-oriented way. Functions are subject to volatility and side-effect rules.

**Syntax:**

```sql
CREATE FUNCTION function_name(parameter_name type)
RETURNS return_type
LANGUAGE sql
AS $$ SELECT expression $$;
```

**Example:**

```sql
CREATE FUNCTION annual_salary(monthly numeric)
RETURNS numeric
LANGUAGE sql
IMMUTABLE
AS $$ SELECT monthly * 12 $$;
```

**Output:**

`SELECT annual_salary(5000);` returns `60000`.

**Explanation:**

The function accepts a numeric value and returns its annualized amount. `IMMUTABLE` is appropriate because the result depends only on its argument.

**Interview Tip:**

Do not mark a function `IMMUTABLE` if it reads tables, current time, session settings, or other changing state.

## 20. Triggers

### Question 20: What is a trigger?
**Answer:**

A trigger runs a trigger function automatically when specified events occur on a table or view, such as `INSERT`, `UPDATE`, or `DELETE`. PostgreSQL trigger logic is implemented by a trigger function returning `trigger`.

**Syntax:**

```sql
CREATE TRIGGER trigger_name
BEFORE INSERT OR UPDATE ON table_name
FOR EACH ROW EXECUTE FUNCTION trigger_function();
```

**Example:**

A `BEFORE UPDATE` trigger can populate an `updated_at` audit column using `NEW.updated_at := now()`.

**Output:**

No standalone result; the trigger affects the write that fires it.

**Explanation:**

The database invokes the trigger for each qualifying row or statement according to its declared timing and level.

**Interview Tip:**

Triggers can make side effects less visible to application developers. Document them, keep them focused, and consider constraints or explicit application logic when those are clearer.

## 21. Window Functions

### Question 21: What is a window function?
**Answer:**

A window function computes a value across a related set of rows while preserving each row in the result. `OVER` defines the partition, ordering, and optional frame.

**Syntax:**

```sql
function_name(expression) OVER (
    PARTITION BY grouping_column
    ORDER BY ordering_column
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
)
```

**Example:**

```sql
SELECT EmployeeID, DepartmentID, Salary,
       avg(Salary) OVER (PARTITION BY DepartmentID) AS dept_avg
FROM Employee;
```

**Output:**

Each employee remains a row and receives their department's average salary.

**Explanation:**

The partition groups rows for calculation without collapsing them as `GROUP BY` would.

**Interview Tip:**

For running calculations, specify an explicit frame when peer-row behavior could alter the result.

## 22. Ranking Functions

### Question 22: How do `ROW_NUMBER`, `RANK`, and `DENSE_RANK` differ?
**Answer:**

`ROW_NUMBER` assigns a unique sequential number. `RANK` gives ties the same rank and leaves gaps afterward. `DENSE_RANK` gives ties the same rank without gaps.

**Syntax:**

```sql
SELECT value,
       row_number() OVER (ORDER BY value DESC) AS rn,
       rank()       OVER (ORDER BY value DESC) AS rnk,
       dense_rank() OVER (ORDER BY value DESC) AS dr
FROM source;
```

**Example:**

For values `100, 90, 90, 80`, ranks are `1,2,2,4`; dense ranks are `1,2,2,3`.

**Output:**

| value | row_number | rank | dense_rank |
|---:|---:|---:|---:|
| 100 | 1 | 1 | 1 |
| 90 | 2 | 2 | 2 |
| 90 | 3 | 2 | 2 |
| 80 | 4 | 4 | 3 |

**Explanation:**

The ranking function's `ORDER BY` defines peer groups. Add a tie-breaker to `ROW_NUMBER` when deterministic row selection is required.

**Interview Tip:**

Clarify whether “top three” means three rows or the top three distinct salary values; the correct ranking function depends on that requirement.

## 23. CASE Statements

### Question 23: How does a `CASE` expression work?
**Answer:**

`CASE` evaluates conditions in order and returns the result for the first true condition. It is an expression and can appear in `SELECT`, `ORDER BY`, or other expressions.

**Syntax:**

```sql
CASE
  WHEN condition THEN result
  ELSE default_result
END
```

**Example:**

```sql
SELECT EmployeeID,
       CASE WHEN Salary >= 100000 THEN 'Senior'
            ELSE 'Standard'
       END AS salary_band
FROM Employee;
```

**Output:**

Employees 1, 2, and 3 are `Senior`; the remaining employees are `Standard`.

**Explanation:**

The first matching branch supplies the output. If `ELSE` is omitted and no branch matches, the result is null.

**Interview Tip:**

Use compatible result types across branches. Avoid encoding business categories in many duplicated `CASE` expressions when a maintained lookup table is more suitable.

## 24. GROUP BY and HAVING

### Question 24: What is the difference between `WHERE` and `HAVING`?
**Answer:**

`WHERE` filters input rows before grouping; `HAVING` filters groups after aggregate values are computed. A query may use both.

**Syntax:**

```sql
SELECT group_column, count(*)
FROM table_name
WHERE row_condition
GROUP BY group_column
HAVING count(*) > threshold;
```

**Example:**

```sql
SELECT DepartmentID, count(*) AS employee_count
FROM Employee
GROUP BY DepartmentID
HAVING count(*) > 2;
```

**Output:**

| DepartmentID | employee_count |
|---:|---:|
| 10 | 3 |
| 20 | 3 |

**Explanation:**

The database groups employees by department, counts rows per group, then keeps only groups whose count exceeds two.

**Interview Tip:**

Move non-aggregate filters into `WHERE` when logically correct; reducing rows before grouping can reduce work.

## 25. UNION and UNION ALL

### Question 25: How do `UNION` and `UNION ALL` differ?
**Answer:**

Both combine compatible query results vertically. `UNION` removes duplicate result rows; `UNION ALL` keeps them and usually avoids the deduplication cost. Each branch must return the same number of columns with compatible types.

**Syntax:**

```sql
SELECT column_a FROM source_a
UNION ALL
SELECT column_a FROM source_b;
```

**Example:**

Combining current and archived order IDs with `UNION ALL` preserves an ID that exists in both sources.

**Output:**

The combined rows, including duplicates.

**Explanation:**

The database appends the second result to the first. Only plain `UNION` applies duplicate elimination across the combined rows.

**Interview Tip:**

Use `UNION ALL` unless distinct rows are part of the requirement. Apply one final `ORDER BY` to sort the combined result.

## 26. DELETE, TRUNCATE, and DROP

### Question 26: How do `DELETE`, `TRUNCATE`, and `DROP` differ?
**Answer:**

`DELETE` removes selected rows and supports `WHERE`; `TRUNCATE` quickly removes all rows from a table (with options for identity restart and cascading); `DROP` removes the table object itself. Transaction, locking, trigger, and identity behavior vary by engine.

**Syntax:**

```sql
DELETE FROM table_name WHERE condition;
TRUNCATE TABLE table_name;
DROP TABLE table_name;
```

**Example:**

```sql
DELETE FROM Orders WHERE OrderDate < DATE '2020-01-01';
```

**Output:**

The matching old orders are deleted; the table definition remains.

**Explanation:**

The predicate scopes the row-level delete. Without `WHERE`, `DELETE` removes every row but leaves the table.

**Interview Tip:**

In PostgreSQL, `TRUNCATE` is transactional, obtains strong locks, and does not fire row-level delete triggers. Verify foreign-key and identity behavior before using it.

## 27. Normalization and Denormalization

### Question 27: What are normalization and denormalization?
**Answer:**

Normalization organizes data to reduce undesirable redundancy and update anomalies. First normal form requires atomic column values; second normal form removes partial dependency on part of a candidate key; third normal form removes transitive dependency on a key. Denormalization intentionally duplicates or precomputes data to improve selected read workloads.

**Syntax:**

There is no single SQL command; normalization is a schema-design process.

**Example:**

Store `DepartmentName` once in `Department` and reference its key from `Employee`, rather than repeating the name on every employee row.

**Output:**

A department rename is performed once in the normalized model.

**Explanation:**

Separating entities reduces inconsistent copies. A reporting system may still use a denormalized star schema or summary table when workload and freshness requirements justify it.

**Interview Tip:**

Explain the trade-off in terms of integrity, write complexity, joins, and workload—not “normalization is always faster.”

## 28. Transactions and ACID Properties

### Question 28: What are the ACID properties?
**Answer:**

Atomicity means all transaction work succeeds or none does; consistency means constraints remain satisfied; isolation controls interaction between concurrent transactions; durability means committed changes survive failures according to the system's guarantees.

**Syntax:**

```sql
BEGIN;
UPDATE account SET balance = balance - 100 WHERE account_id = 1;
UPDATE account SET balance = balance + 100 WHERE account_id = 2;
COMMIT;
```

**Example:**

Two account updates form one transfer transaction; if either operation fails, the transaction can be rolled back.

**Output:**

After commit, the total transferred amount remains conserved.

**Explanation:**

The transaction groups related writes. Constraints and isolation settings help maintain correctness under concurrency; commit makes the result durable under database guarantees.

**Interview Tip:**

Mention that PostgreSQL defaults to `READ COMMITTED`, and discuss whether the application needs a stronger isolation level or explicit locking.

## 29. Query Optimization

### Question 29: What does a query optimizer do?
**Answer:**

The optimizer estimates alternative execution plans using query structure, indexes, table statistics, and cost models, then selects a plan it expects to be efficient. Actual runtime can differ from estimated cost due to skew, stale statistics, cache state, or concurrency.

**Syntax:**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT ...;
```

**Example:**

Explain a slow query on representative data, then inspect scan type, row estimates versus actual rows, join strategy, and buffer reads.

**Output:**

A plan tree with estimated/actual timing, row counts, and buffer metrics.

**Explanation:**

`EXPLAIN` shows the planned operators. `ANALYZE` executes the statement and reports actual measurements, so use care with statements that modify data.

**Interview Tip:**

`EXPLAIN ANALYZE` executes the query. For DML, wrap a safe test in a transaction and roll it back if appropriate.

## 30. SQL Performance Tuning

### Question 30: What is a disciplined SQL tuning process?
**Answer:**

Reproduce the workload, capture a baseline, inspect the execution plan, validate row estimates and bottlenecks, make one targeted change, then measure again under comparable conditions. Check correctness, concurrency, and write-side cost as well as latency.

**Syntax:**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT OrderID, Amount
FROM Orders
WHERE CustomerID = 101;
```

**Example:**

If frequent customer lookups scan a large orders table, evaluate an index on `CustomerID` and compare the plan and write overhead.

**Output:**

An evidence-based plan comparison; a faster plan is not guaranteed by adding the index.

**Explanation:**

The workflow separates symptoms from causes. It avoids optimizations based on assumptions and confirms that a change benefits the real access pattern.

**Interview Tip:**

Discuss sargability, selectivity, statistics, network transfer, N+1 queries, and lock contention—not only indexes.

## 31. Temporary Tables

### Question 31: What is a temporary table?
**Answer:**

A temporary table stores session- or transaction-scoped intermediate data. PostgreSQL drops it at session end by default, or at transaction end with `ON COMMIT DROP`. It is useful when an intermediate result is reused or needs indexes/statistics.

**Syntax:**

```sql
CREATE TEMP TABLE temp_result ON COMMIT DROP AS
SELECT ...;
```

**Example:**

```sql
CREATE TEMP TABLE high_value_orders AS
SELECT * FROM Orders WHERE Amount >= 250;
```

**Output:**

A temporary relation containing matching order rows.

**Explanation:**

The query materializes qualifying rows into a session-local table for later statements.

**Interview Tip:**

Temporary tables have lifecycle and connection-pooling implications. A CTE is often simpler for a result used only once.

## 32. Recursive CTE

### Question 32: How does a recursive CTE work?
**Answer:**

A recursive CTE has an anchor query and a recursive term joined using `UNION` or `UNION ALL`. The anchor seeds the result; each iteration feeds prior output to the recursive term until no more rows are produced or a termination condition stops recursion.

**Syntax:**

```sql
WITH RECURSIVE cte AS (
    anchor_query
    UNION ALL
    recursive_query
)
SELECT * FROM cte;
```

**Example:**

The employee hierarchy exercise in question 55 walks from a manager to their direct and indirect reports.

**Output:**

One row per reachable employee with a computed hierarchy depth.

**Explanation:**

The anchor identifies the starting row. The recursive term finds children of rows already found. A correct termination condition and cycle strategy are essential.

**Interview Tip:**

Protect against cycles in hierarchical data; PostgreSQL also supports a `CYCLE` clause in recursive queries in current releases.

## 33. EXISTS and NOT EXISTS

### Question 33: When should you use `EXISTS`?
**Answer:**

`EXISTS` tests whether a subquery returns at least one row. It is a natural expression of a semijoin; `NOT EXISTS` finds rows with no matching related row. The subquery's selected value is irrelevant.

**Syntax:**

```sql
SELECT c.CustomerID
FROM Customer c
WHERE EXISTS (
    SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
);
```

**Example:**

The query returns customers who have placed at least one order.

**Output:**

Customer IDs: `101, 102, 103`.

**Explanation:**

For each customer, the correlated subquery checks whether a matching order exists. It does not duplicate customers when there are multiple orders.

**Interview Tip:**

Prefer `NOT EXISTS` over `NOT IN` when the subquery can contain nulls.

## 34. IN and NOT IN

### Question 34: What is the NULL trap with `NOT IN`?
**Answer:**

`IN` tests whether a value equals any item in a set. If a `NOT IN` list or subquery contains null and no equality match is found, the result can be unknown rather than true, filtering the row out. Use `NOT EXISTS` or explicitly exclude nulls when appropriate.

**Syntax:**

```sql
WHERE x IN (SELECT key FROM source)
```

**Example:**

```sql
SELECT 5 NOT IN (1, NULL);
```

**Output:**

`NULL` (unknown), not `TRUE`.

**Explanation:**

SQL cannot determine that 5 differs from an unknown value, so the predicate is unknown. A `WHERE` clause retains only true rows.

**Interview Tip:**

Test nullable membership keys explicitly; do not mechanically replace every `IN` with a join.

## 35. NULL Handling

### Question 35: How do you test and replace NULL values?
**Answer:**

Use `IS NULL` and `IS NOT NULL`; ordinary equality comparisons with null produce unknown. PostgreSQL provides `COALESCE` to return the first non-null value and `NULLIF` to turn a matching value into null.

**Syntax:**

```sql
COALESCE(expression, fallback)
NULLIF(expression, comparison_value)
```

**Example:**

```sql
SELECT CustomerID, coalesce(City, 'Unknown') AS city
FROM Customer
WHERE City IS NULL;
```

**Output:**

| CustomerID | city |
|---:|---|
| 104 | Unknown |

**Explanation:**

The predicate selects the null city. `COALESCE` provides a display value without changing the stored value.

**Interview Tip:**

Do not use a sentinel value for null unless the domain guarantees it cannot be a legitimate value.

## 36. SQL Security and Permissions

### Question 36: How do SQL permissions work?
**Answer:**

Database roles receive privileges on objects and can inherit membership in other roles. Apply least privilege: grant only the needed actions on the needed schemas and objects. Use parameterized queries to keep data separate from SQL code.

**Syntax:**

```sql
GRANT SELECT ON TABLE reporting_view TO analyst_role;
REVOKE INSERT ON TABLE reporting_view FROM analyst_role;
```

**Example:**

Grant a reporting role read access to a view rather than broad write access to base tables.

**Output:**

The role can select from the granted view, subject to ownership and security settings.

**Explanation:**

Privileges are checked by the database at access time. A narrowly scoped view or role reduces accidental and unauthorized access.

**Interview Tip:**

Never build SQL by concatenating untrusted input. Use bound parameters; escaping alone is not a robust substitute.

## 37. Real-World SQL Scenarios

### Question 37: How would you make a daily sales report reliable?
**Answer:**

Define the reporting time zone and date boundary, specify whether canceled/refunded orders count, aggregate from a stable source of truth, and handle late-arriving or corrected records. Make the query repeatable and reconcile totals against operational data.

**Syntax:**

```sql
SELECT OrderDate, sum(Amount) AS gross_sales
FROM Orders
WHERE OrderDate >= DATE '2025-02-01'
  AND OrderDate <  DATE '2025-03-01'
GROUP BY OrderDate
ORDER BY OrderDate;
```

**Example:**

The query reports daily order amount for February 2025.

**Output:**

| OrderDate | gross_sales |
|---|---:|
| 2025-02-10 | 300.00 |
| 2025-02-12 | 125.00 |
| 2025-02-20 | 50.00 |

**Explanation:**

The half-open date interval selects all February orders. Aggregation groups the amount by order date.

**Interview Tip:**

Ask what “sales” means—booked, shipped, paid, net of refunds, or recognized revenue—before writing the production metric.

## 38. SQL Coding Interview Questions

### Question 38: What should you clarify before writing an interview query?
**Answer:**

Confirm the table grain, key uniqueness, nullability, tie behavior, date boundary, and whether the result should include ties. State assumptions before coding; the same wording can imply different valid queries.

**Syntax:**

There is no special syntax; use explicit predicates, ordering, and deterministic tie-breakers.

**Example:**

For “second-highest salary,” clarify whether that means the second distinct salary or the second employee row after sorting.

**Output:**

An unambiguous problem definition and result shape.

**Explanation:**

Clarifying the expected grain prevents accidental duplicates or missing ties and helps select `DENSE_RANK`, `ROW_NUMBER`, or an aggregate.

**Interview Tip:**

Explain assumptions and edge cases, then walk through the query on a small example.

### Question 39: Find the second-highest distinct salary.
**Answer:**

Return the second-largest distinct salary. If fewer than two distinct salaries exist, the query returns no row.

**Syntax:**

```sql
SELECT DISTINCT Salary
FROM Employee
ORDER BY Salary DESC
OFFSET 1 LIMIT 1;
```

**Example:**

**Problem statement:** Find the second-highest distinct salary.  
**Sample table structure:** Shared `Employee(EmployeeID, Salary, ...)`.  
**Sample input data:** Salaries are `150000, 120000, 120000, 90000, 85000, 70000, 60000, 90000`.

**Output:**

| salary |
|---:|
| 120000.00 |

**Explanation:**

`DISTINCT` reduces the values to `150000, 120000, 90000, 85000, 70000, 60000`. Descending order puts the second distinct value at offset one. `LIMIT 1` returns it.

**Interview Tip:**

This formulation is PostgreSQL syntax. SQL Server uses `OFFSET 1 ROWS FETCH NEXT 1 ROW ONLY`; Oracle commonly uses `FETCH` or `ROW_NUMBER`.

**SQL query:**

```sql
SELECT DISTINCT Salary
FROM Employee
ORDER BY Salary DESC
OFFSET 1
LIMIT 1;
```

**Alternative solution:**

```sql
SELECT max(Salary) AS second_highest_salary
FROM Employee
WHERE Salary < (SELECT max(Salary) FROM Employee);
```

The aggregate version returns one row containing `NULL` if there is no second distinct salary.

### Question 40: Find the nth-highest distinct salary.
**Answer:**

Rank distinct salary values in descending order and select rank `n`. This solution accepts `n` as an input parameter in application code.

**Syntax:**

```sql
DENSE_RANK() OVER (ORDER BY Salary DESC)
```

**Example:**

**Problem statement:** Find the third-highest distinct salary.  
**Sample table structure:** Shared `Employee`.  
**Sample input data:** Distinct salaries are `150000, 120000, 90000, 85000, 70000, 60000`.

**SQL query:**

```sql
WITH ranked AS (
    SELECT Salary,
           dense_rank() OVER (ORDER BY Salary DESC) AS salary_rank
    FROM Employee
)
SELECT DISTINCT Salary
FROM ranked
WHERE salary_rank = 3;
```

**Output:**

| salary |
|---:|
| 90000.00 |

**Explanation:**

`DENSE_RANK` assigns equal ranks to equal salaries and does not leave gaps. Rank 3 therefore means the third distinct salary value, with both employees at that salary represented as one value by the final `DISTINCT`.

**Interview Tip:**

If the question requests the third employee row rather than the third distinct salary, use `ROW_NUMBER` with a deterministic tie-breaker.

**Sample input data and structure:** Shared `Employee`; the salaries are as listed above.  
**Alternative solution:**

```sql
SELECT DISTINCT Salary
FROM Employee
ORDER BY Salary DESC
OFFSET 2
LIMIT 1;
```

### Question 41: Find duplicate employee names.
**Answer:**

Group by the columns that define a duplicate and retain groups with more than one row. Here, a duplicate is defined as the same first and last name; a production definition might use email or another business key.

**Syntax:**

```sql
GROUP BY duplicate_key
HAVING count(*) > 1
```

**Example:**

**Problem statement:** Find repeated first/last-name combinations.  
**Sample table structure:** `Employee(EmployeeID, FirstName, LastName, ...)`.  
**Sample input data:** Add a second employee row with the same `FirstName` and `LastName` to test the duplicate case.

**SQL query:**

```sql
SELECT FirstName, LastName, count(*) AS occurrences
FROM Employee
GROUP BY FirstName, LastName
HAVING count(*) > 1;
```

**Output:**

With the shared seed data alone, no rows are returned. If two rows are named `Kai Lee`, output includes `Kai | Lee | 2`.

**Explanation:**

Grouping collects rows with identical names. `HAVING` filters to groups whose count exceeds one.

**Interview Tip:**

Define duplicates by the business key, not by every column; including a unique ID makes every row appear unique.

**Alternative solution:**

```sql
SELECT e.*
FROM Employee e
WHERE EXISTS (
    SELECT 1
    FROM Employee x
    WHERE x.FirstName = e.FirstName
      AND x.LastName = e.LastName
      AND x.EmployeeID <> e.EmployeeID
);
```

### Question 42: Delete duplicate records while retaining one.
**Answer:**

Partition rows by the chosen duplicate key, assign a deterministic row number, and delete rows numbered above one. The example uses names only to demonstrate; use a genuine business key for real data.

**Syntax:**

```sql
row_number() OVER (PARTITION BY duplicate_key ORDER BY survivor_key)
```

**Example:**

**Problem statement:** Retain the lowest `EmployeeID` for each identical name.  
**Sample table structure:** Shared `Employee`.  
**Sample input data:** Insert duplicate names with distinct employee IDs in a transaction before testing.

**SQL query:**

```sql
WITH ranked AS (
    SELECT EmployeeID,
           row_number() OVER (
               PARTITION BY FirstName, LastName
               ORDER BY EmployeeID
           ) AS rn
    FROM Employee
)
DELETE FROM Employee e
USING ranked r
WHERE e.EmployeeID = r.EmployeeID
  AND r.rn > 1;
```

**Output:**

The duplicate rows are deleted; one row per name remains (based on the lowest ID).

**Explanation:**

The CTE ranks each duplicate group. PostgreSQL's `DELETE ... USING` removes rows matched to rank greater than one.

**Interview Tip:**

Preview the `ranked` CTE with `SELECT` first, back up important data, and perform cleanup in a transaction. Decide how nulls should group.

**Alternative solution:**

Use a staging table with a unique constraint and insert one chosen row per key; this can be safer for large or heavily constrained cleanup tasks.

### Question 43: Find employees earning more than their department average.
**Answer:**

Compare each employee's salary with the average salary for their department.

**Syntax:**

```sql
salary > avg(salary) OVER (PARTITION BY department_id)
```

**Example:**

**Problem statement:** Return employees above the average salary of their department.  
**Sample table structure:** Shared `Employee`.  
**Sample input data:** Engineering: 150000, 120000, 120000; Sales: 90000, 85000, 90000; HR: 70000, 60000.

**SQL query:**

```sql
SELECT EmployeeID, FirstName, DepartmentID, Salary
FROM (
    SELECT e.*,
           avg(Salary) OVER (PARTITION BY DepartmentID) AS dept_avg
    FROM Employee e
) s
WHERE Salary > dept_avg
ORDER BY DepartmentID, Salary DESC;
```

**Output:**

| EmployeeID | FirstName | DepartmentID | Salary |
|---:|---|---:|---:|
| 1 | Ava | 10 | 150000.00 |
| 4 | Liam | 20 | 90000.00 |
| 8 | Omar | 20 | 90000.00 |
| 6 | Ethan | 30 | 70000.00 |

**Explanation:**

The inner query computes a department average for every employee. The outer query filters out employees whose salary is not greater than that value.

**Interview Tip:**

An aggregate-and-join solution can be clearer when the average must be reused or filtered before the employee comparison.

**Alternative solution:**

```sql
SELECT e.EmployeeID, e.FirstName, e.DepartmentID, e.Salary
FROM Employee e
JOIN (
    SELECT DepartmentID, avg(Salary) AS dept_avg
    FROM Employee
    GROUP BY DepartmentID
) a USING (DepartmentID)
WHERE e.Salary > a.dept_avg;
```

### Question 44: Find employees who joined in the last 30 days.
**Answer:**

Use a date range relative to a chosen reference date. For repeatable testing, use a fixed `as_of` date rather than relying on the wall clock.

**Syntax:**

```sql
JoiningDate >= CURRENT_DATE - INTERVAL '30 days'
```

**Example:**

**Problem statement:** Find employees hired within the last 30 calendar days, including today.  
**Sample table structure:** Shared `Employee(EmployeeID, JoiningDate, ...)`.  
**Sample input data:** Shared seed has employee 7 joining `2025-11-15`; evaluate as of `2025-11-27`.

**SQL query:**

```sql
SELECT EmployeeID, FirstName, JoiningDate
FROM Employee
WHERE JoiningDate >= DATE '2025-11-27' - INTERVAL '30 days'
  AND JoiningDate <= DATE '2025-11-27'
ORDER BY JoiningDate DESC;
```

**Output:**

| EmployeeID | FirstName | JoiningDate |
|---:|---|---|
| 7 | Zoe | 2025-11-15 |

**Explanation:**

The fixed date makes the example deterministic. The lower bound is 30 days before the as-of date; the upper bound excludes future joining dates.

**Interview Tip:**

Clarify whether “last 30 days” means rolling 720 hours, 30 calendar dates, or the current month-to-date.

**Alternative solution:**

For a live date-based report, replace the fixed date with `CURRENT_DATE`.

### Question 45: Find the highest-paid employee in each department.
**Answer:**

Use `RANK` to include ties for the highest salary in every department.

**Syntax:**

```sql
rank() OVER (PARTITION BY department_id ORDER BY salary DESC)
```

**Example:**

**Problem statement:** Return all employees tied for the maximum salary in their department.  
**Sample table structure:** Shared `Employee`.  
**Sample input data:** Sales has two employees paid 90000.

**SQL query:**

```sql
WITH ranked AS (
    SELECT e.*,
           rank() OVER (
               PARTITION BY DepartmentID
               ORDER BY Salary DESC
           ) AS salary_rank
    FROM Employee e
)
SELECT EmployeeID, FirstName, DepartmentID, Salary
FROM ranked
WHERE salary_rank = 1
ORDER BY DepartmentID, EmployeeID;
```

**Output:**

| EmployeeID | FirstName | DepartmentID | Salary |
|---:|---|---:|---:|
| 1 | Ava | 10 | 150000.00 |
| 4 | Liam | 20 | 90000.00 |
| 8 | Omar | 20 | 90000.00 |
| 6 | Ethan | 30 | 70000.00 |

**Explanation:**

Each department is ranked independently. Rank 1 includes every tied maximum.

**Interview Tip:**

For exactly one employee per department, use `ROW_NUMBER` and include a stable tie-breaker such as `EmployeeID`.

### Question 46: Find employees without a manager.
**Answer:**

For this schema, a null `ManagerID` indicates no manager. If missing manager values can also mean unknown or not yet assigned, clarify the domain semantics.

**Syntax:**

```sql
WHERE ManagerID IS NULL
```

**Example:**

**Problem statement:** Return employees with no recorded manager.  
**Sample table structure:** `Employee(EmployeeID, ManagerID, ...)`.  
**Sample input data:** Employee 1 has a null manager.

**SQL query:**

```sql
SELECT EmployeeID, FirstName, LastName
FROM Employee
WHERE ManagerID IS NULL;
```

**Output:**

| EmployeeID | FirstName | LastName |
|---:|---|---|
| 1 | Ava | Patel |

**Explanation:**

`IS NULL` correctly tests for a missing manager. Equality with null would not return the row.

**Interview Tip:**

If employees can reference a manager in another business unit or an external identity, model that rule explicitly rather than overloading null.

### Question 47: Find departments with more than five employees.
**Answer:**

Group employees by department and filter aggregate counts using `HAVING`.

**Syntax:**

```sql
GROUP BY DepartmentID
HAVING count(*) > 5
```

**Example:**

**Problem statement:** Return department IDs with more than five employees.  
**Sample table structure:** Shared `Employee` and `Department`.  
**Sample input data:** Seed departments have employee counts 3, 3, and 2; add rows to test a qualifying department.

**SQL query:**

```sql
SELECT d.DepartmentID, d.DepartmentName, count(e.EmployeeID) AS employee_count
FROM Department d
JOIN Employee e USING (DepartmentID)
GROUP BY d.DepartmentID, d.DepartmentName
HAVING count(e.EmployeeID) > 5;
```

**Output:**

No rows for the shared seed data. A department with six employees appears with count 6.

**Explanation:**

The join associates employees with departments. Grouping produces one row per department and `HAVING` filters the grouped counts.

**Interview Tip:**

Use a `LEFT JOIN` if departments with zero employees must also be considered; count a non-null employee key, not `count(*)`.

### Question 48: Find consecutive login dates.
**Answer:**

Deduplicate logins to one row per user and day, then use `LAG` to identify adjacent calendar dates. Consecutive pairs can be extended into streaks with gaps-and-islands logic.

**Syntax:**

```sql
login_date = previous_login_date + 1
```

**Example:**

**Problem statement:** Find users with at least one pair of consecutive login dates.  
**Sample table structure:** `Login(UserID integer, LoginAt timestamptz)` (assumed).  
**Sample input data:** User 7 logs in on `2025-03-01`, `2025-03-02`, and `2025-03-04`.

**SQL query:**

```sql
WITH daily AS (
    SELECT DISTINCT UserID, LoginAt::date AS login_date
    FROM Login
),
with_previous AS (
    SELECT UserID, login_date,
           lag(login_date) OVER (
               PARTITION BY UserID ORDER BY login_date
           ) AS previous_date
    FROM daily
)
SELECT UserID, previous_date, login_date
FROM with_previous
WHERE login_date = previous_date + 1
ORDER BY UserID, login_date;
```

**Output:**

| UserID | previous_date | login_date |
|---:|---|---|
| 7 | 2025-03-01 | 2025-03-02 |

**Explanation:**

The first CTE collapses multiple logins on the same day. `LAG` obtains the preceding date per user, and the final predicate retains one-day gaps.

**Interview Tip:**

Convert timestamps to dates in the intended business time zone before deduplication; UTC date and local date may differ.

### Question 49: Calculate a running total.
**Answer:**

Use a windowed `SUM` with a stable ordering and an explicit row frame.

**Syntax:**

```sql
sum(amount) OVER (
  PARTITION BY customer_id ORDER BY order_date, order_id
  ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
)
```

**Example:**

**Problem statement:** Calculate each customer's cumulative order amount.  
**Sample table structure:** Shared `Orders`.  
**Sample input data:** Customer 101 orders: 250 on Jan 5, 300 on Feb 10, 50 on Feb 20.

**SQL query:**

```sql
SELECT CustomerID, OrderDate, OrderID, Amount,
       sum(Amount) OVER (
           PARTITION BY CustomerID
           ORDER BY OrderDate, OrderID
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM Orders
ORDER BY CustomerID, OrderDate, OrderID;
```

**Output:**

| CustomerID | OrderDate | Amount | running_total |
|---:|---|---:|---:|
| 101 | 2025-01-05 | 250.00 | 250.00 |
| 101 | 2025-02-10 | 300.00 | 550.00 |
| 101 | 2025-02-20 | 50.00 | 600.00 |

**Explanation:**

The partition resets the total per customer. The ordered frame accumulates from the first row through the current row.

**Interview Tip:**

Include a tie-breaker in the ordering so rows on the same date accumulate deterministically.

### Question 50: Calculate cumulative monthly sales.
**Answer:**

Aggregate sales by month first, then apply a running sum across the monthly totals.

**Syntax:**

```sql
date_trunc('month', SaleDate)
```

**Example:**

**Problem statement:** Calculate monthly revenue and cumulative revenue across the sample sales.  
**Sample table structure:** Shared `Sales(SaleDate, Quantity, UnitPrice, ...)`.  
**Sample input data:** January revenue is 235; February is 320; March is 100.

**SQL query:**

```sql
WITH monthly AS (
    SELECT date_trunc('month', SaleDate)::date AS month_start,
           sum(Quantity * UnitPrice) AS revenue
    FROM Sales
    GROUP BY date_trunc('month', SaleDate)::date
)
SELECT month_start, revenue,
       sum(revenue) OVER (ORDER BY month_start) AS cumulative_revenue
FROM monthly
ORDER BY month_start;
```

**Output:**

| month_start | revenue | cumulative_revenue |
|---|---:|---:|
| 2025-01-01 | 235.00 | 235.00 |
| 2025-02-01 | 320.00 | 555.00 |
| 2025-03-01 | 100.00 | 655.00 |

**Explanation:**

The `monthly` CTE creates one row per month. The windowed sum accumulates those monthly amounts in chronological order.

**Interview Tip:**

If months with no sales must appear, join the aggregate to a calendar table and coalesce missing revenue to zero.

### Question 51: Find the top three salaries in each department.
**Answer:**

Use `DENSE_RANK` when the requirement is the top three distinct salary levels and ties should be included.

**Syntax:**

```sql
dense_rank() OVER (PARTITION BY DepartmentID ORDER BY Salary DESC)
```

**Example:**

**Problem statement:** Return employees whose salary is among the top three distinct values in their department.  
**Sample table structure:** Shared `Employee`.  
**Sample input data:** Sales salaries are 90000, 90000, and 85000.

**SQL query:**

```sql
WITH ranked AS (
    SELECT e.*,
           dense_rank() OVER (
               PARTITION BY DepartmentID ORDER BY Salary DESC
           ) AS salary_level
    FROM Employee e
)
SELECT DepartmentID, EmployeeID, FirstName, Salary
FROM ranked
WHERE salary_level <= 3
ORDER BY DepartmentID, salary_level, EmployeeID;
```

**Output:**

All seed employees appear because each department has at most three distinct salary levels.

**Explanation:**

The ranking restarts for each department. Every employee at one of the top three distinct salary values is retained.

**Interview Tip:**

Use `ROW_NUMBER() <= 3` if you need exactly three rows per department (where possible), not three distinct salary levels.

### Question 52: Find missing numbers in a sequence.
**Answer:**

Generate or identify the expected sequence and anti-join it to the observed values. This PostgreSQL example checks integer IDs in a known inclusive range.

**Syntax:**

```sql
generate_series(start_value, end_value)
```

**Example:**

**Problem statement:** Find missing IDs from 1 through 10.  
**Sample table structure:** `SequenceValue(Value integer PRIMARY KEY)`.  
**Sample input data:** `1, 2, 3, 5, 6, 9, 10`.

**SQL query:**

```sql
WITH expected AS (
    SELECT generate_series(1, 10) AS value
)
SELECT e.value AS missing_value
FROM expected e
WHERE NOT EXISTS (
    SELECT 1
    FROM SequenceValue s
    WHERE s.Value = e.value
)
ORDER BY e.value;
```

**Output:**

| missing_value |
|---:|
| 4 |
| 7 |
| 8 |

**Explanation:**

`generate_series` creates the expected values. `NOT EXISTS` retains generated values absent from the source table.

**Interview Tip:**

For a large or unbounded sequence, use a calendar/number table or derive gaps with `LEAD`; do not generate an arbitrarily large range.

### Question 53: Find employees earning the same salary.
**Answer:**

Count employees per salary and join those groups back to employee rows. This returns every employee whose salary is shared by at least one other employee.

**Syntax:**

```sql
GROUP BY Salary
HAVING count(*) > 1
```

**Example:**

**Problem statement:** List employees with a salary shared by another employee.  
**Sample table structure:** Shared `Employee`.  
**Sample input data:** Salaries 120000 and 90000 each occur twice.

**SQL query:**

```sql
SELECT e.EmployeeID, e.FirstName, e.Salary
FROM Employee e
JOIN (
    SELECT Salary
    FROM Employee
    GROUP BY Salary
    HAVING count(*) > 1
) d USING (Salary)
ORDER BY e.Salary DESC, e.EmployeeID;
```

**Output:**

| EmployeeID | FirstName | Salary |
|---:|---|---:|
| 2 | Noah | 120000.00 |
| 3 | Mia | 120000.00 |
| 4 | Liam | 90000.00 |
| 8 | Omar | 90000.00 |

**Explanation:**

The derived table finds repeated salary values. Joining it back returns the employee detail rows for those values.

**Interview Tip:**

Salary equality here is exact numeric equality. If comparison is by rounded pay band, define the rounding rule explicitly.

### Question 54: Calculate month-over-month sales growth.
**Answer:**

Aggregate revenue per month, use `LAG` to get the previous month's revenue, then calculate percentage change. Define behavior when prior revenue is zero.

**Syntax:**

```sql
(current_revenue - previous_revenue) / previous_revenue * 100
```

**Example:**

**Problem statement:** Calculate month-over-month percentage revenue change.  
**Sample table structure:** Shared `Sales`.  
**Sample input data:** Monthly totals: Jan 235, Feb 320, Mar 100.

**SQL query:**

```sql
WITH monthly AS (
    SELECT date_trunc('month', SaleDate)::date AS month_start,
           sum(Quantity * UnitPrice) AS revenue
    FROM Sales
    GROUP BY date_trunc('month', SaleDate)::date
),
with_prior AS (
    SELECT month_start, revenue,
           lag(revenue) OVER (ORDER BY month_start) AS prior_revenue
    FROM monthly
)
SELECT month_start, revenue, prior_revenue,
       round(100.0 * (revenue - prior_revenue) / nullif(prior_revenue, 0), 2)
           AS growth_percent
FROM with_prior
ORDER BY month_start;
```

**Output:**

| month_start | revenue | prior_revenue | growth_percent |
|---|---:|---:|---:|
| 2025-01-01 | 235.00 | NULL | NULL |
| 2025-02-01 | 320.00 | 235.00 | 36.17 |
| 2025-03-01 | 100.00 | 320.00 | -68.75 |

**Explanation:**

The first CTE calculates monthly revenue. `LAG` aligns each month with the previous available month; `NULLIF` prevents division by zero.

**Interview Tip:**

If missing months should count as zero, create a complete month series before applying `LAG`.

### Question 55: Find customers who never placed an order.
**Answer:**

Use `NOT EXISTS` to return customers with no matching order.

**Syntax:**

```sql
WHERE NOT EXISTS (
  SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
)
```

**Example:**

**Problem statement:** List customers with zero orders.  
**Sample table structure:** Shared `Customer` and `Orders`.  
**Sample input data:** Customer 104 has no order.

**SQL query:**

```sql
SELECT c.CustomerID, c.CustomerName
FROM Customer c
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.CustomerID = c.CustomerID
)
ORDER BY c.CustomerID;
```

**Output:**

| CustomerID | CustomerName |
|---:|---|
| 104 | Delta Works |

**Explanation:**

For each customer, the correlated subquery checks for an order. The outer query keeps only customers for whom none exists.

**Interview Tip:**

A `LEFT JOIN ... WHERE o.OrderID IS NULL` is another valid anti-join; test the non-nullable key, not an optional column.

### Question 56: Find the latest record for each customer.
**Answer:**

Rank each customer's orders newest-first and select rank one. Add a tie-breaker so the result is deterministic when timestamps or dates tie.

**Syntax:**

```sql
row_number() OVER (
  PARTITION BY CustomerID ORDER BY OrderDate DESC, OrderID DESC
)
```

**Example:**

**Problem statement:** Return the latest order for each customer.  
**Sample table structure:** Shared `Orders`.  
**Sample input data:** Customer 101 orders on Jan 5, Feb 10, and Feb 20.

**SQL query:**

```sql
WITH ranked AS (
    SELECT o.*,
           row_number() OVER (
               PARTITION BY CustomerID
               ORDER BY OrderDate DESC, OrderID DESC
           ) AS rn
    FROM Orders o
)
SELECT CustomerID, OrderID, OrderDate, Amount
FROM ranked
WHERE rn = 1
ORDER BY CustomerID;
```

**Output:**

| CustomerID | OrderID | OrderDate | Amount |
|---:|---:|---|---:|
| 101 | 1004 | 2025-02-20 | 50.00 |
| 102 | 1003 | 2025-02-12 | 125.00 |
| 103 | 1005 | 2025-03-01 | 400.00 |

**Explanation:**

The window assigns one sequence per customer. The first row after descending date and ID ordering is the latest order.

**Interview Tip:**

If all records tied for latest should be returned, use `RANK` instead of `ROW_NUMBER`.

### Question 57: Find the difference between current and previous salaries.
**Answer:**

Use `LAG` to compare each employee's salary with the previous salary in a chosen ordering. The definition of “previous” must be stated.

**Syntax:**

```sql
salary - lag(salary) OVER (PARTITION BY employee_id ORDER BY effective_date)
```

**Example:**

**Problem statement:** For each employee salary-history row, calculate the change from the preceding effective record.  
**Sample table structure:** `SalaryHistory(EmployeeID, EffectiveDate, Salary)`.  
**Sample input data:** Employee 2 has 100000 on Jan 1 and 110000 on Jul 1.

**SQL query:**

```sql
SELECT EmployeeID, EffectiveDate, Salary,
       Salary - lag(Salary) OVER (
           PARTITION BY EmployeeID ORDER BY EffectiveDate
       ) AS salary_change
FROM SalaryHistory
ORDER BY EmployeeID, EffectiveDate;
```

**Output:**

| EmployeeID | EffectiveDate | Salary | salary_change |
|---:|---|---:|---:|
| 2 | 2025-01-01 | 100000.00 | NULL |
| 2 | 2025-07-01 | 110000.00 | 10000.00 |

**Explanation:**

`LAG` retrieves the salary from the previous history row for that employee. The first row has no predecessor, so its difference is null.

**Interview Tip:**

The shared `Employee` table stores only current salary; use a history table for changes over time. Do not infer historical salary changes from current employee rows.

### Question 58: Build an employee-manager hierarchy.
**Answer:**

Use a recursive CTE starting from the top-level employee and repeatedly find direct reports. Track depth and include a cycle guard in systems where hierarchy data may be invalid.

**Syntax:**

```sql
WITH RECURSIVE hierarchy AS (
  anchor
  UNION ALL
  recursive_term
)
SELECT ... FROM hierarchy;
```

**Example:**

**Problem statement:** List all employees under employee 1 and their depth.  
**Sample table structure:** Shared `Employee(EmployeeID, ManagerID, ...)`.  
**Sample input data:** Employee 1 manages 2, 3, 4, and 6 either directly or through managers.

**SQL query:**

```sql
WITH RECURSIVE hierarchy AS (
    SELECT EmployeeID, FirstName, ManagerID, 0 AS depth,
           ARRAY[EmployeeID] AS path
    FROM Employee
    WHERE EmployeeID = 1
  UNION ALL
    SELECT e.EmployeeID, e.FirstName, e.ManagerID, h.depth + 1,
           h.path || e.EmployeeID
    FROM Employee e
    JOIN hierarchy h ON e.ManagerID = h.EmployeeID
    WHERE NOT e.EmployeeID = ANY (h.path)
)
SELECT EmployeeID, FirstName, ManagerID, depth
FROM hierarchy
ORDER BY depth, EmployeeID;
```

**Output:**

| EmployeeID | FirstName | ManagerID | depth |
|---:|---|---:|---:|
| 1 | Ava | NULL | 0 |
| 2 | Noah | 1 | 1 |
| 3 | Mia | 1 | 1 |
| 4 | Liam | 1 | 1 |
| 6 | Ethan | 1 | 1 |
| 5 | Emma | 4 | 2 |
| 8 | Omar | 4 | 2 |
| 7 | Zoe | 6 | 2 |

**Explanation:**

The anchor selects employee 1. The recursive member finds employees whose manager is already in the hierarchy, increments depth, and tracks visited IDs to prevent cycles.

**Interview Tip:**

For a subtree rather than the whole organization, anchor at the requested manager. Consider maximum depth and data integrity safeguards.

## 39. Advanced SQL Interview Questions

### Question 59: What is transaction isolation, and what anomalies can occur?
**Answer:**

Isolation defines what concurrent transactions can observe. Common anomalies include dirty reads, non-repeatable reads, and phantoms; serializable isolation aims to provide behavior equivalent to some serial execution, though transactions may need retry after serialization failures. PostgreSQL uses MVCC and does not allow dirty reads.

**Syntax:**

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- read and write statements
COMMIT;
```

**Example:**

Two concurrent transactions decrementing inventory should not both sell the last unit. Use an atomic conditional update or appropriate locking/isolation.

**Output:**

One operation succeeds; conflicting work may wait, affect zero rows, or receive a serialization error depending on the design.

**Explanation:**

Isolation controls visibility and conflict handling. Correctness requires handling retries and checking affected-row counts.

**Interview Tip:**

Choose isolation based on invariants and test concurrent behavior; stronger isolation is not a substitute for correct transaction design.

### Question 60: What is a covering index?
**Answer:**

A covering index contains all columns needed by a query, allowing the engine to satisfy it from the index in some cases. PostgreSQL supports non-key included columns via `INCLUDE`; an index-only scan still depends on visibility-map state.

**Syntax:**

```sql
CREATE INDEX idx ON Orders (CustomerID, OrderDate) INCLUDE (Amount);
```

**Example:**

The index may support a query filtering by customer and date while returning the amount.

**Output:**

No direct output; inspect the plan for an index-only scan.

**Explanation:**

Key columns support search and ordering; included columns are stored for retrieval but do not participate in index ordering.

**Interview Tip:**

Covering indexes increase storage and write cost. Confirm the plan and workload before adding included columns.

### Question 61: What is a partial index?
**Answer:**

A partial index indexes only rows satisfying a predicate, reducing size and maintenance when queries frequently target a subset.

**Syntax:**

```sql
CREATE INDEX active_order_idx
ON Orders (CustomerID, OrderDate)
WHERE Amount > 0;
```

**Example:**

An index on unprocessed jobs where `processed_at IS NULL` can be smaller than indexing every historical job.

**Output:**

No query output; the index is available when the query predicate implies the index predicate.

**Explanation:**

The planner can use the index only when it can prove the query is restricted to indexed rows.

**Interview Tip:**

Ensure parameterized predicates still allow the planner to recognize the partial-index condition in the actual plan.

### Question 62: What is a lateral join?
**Answer:**

`LATERAL` allows a `FROM` subquery to reference columns from preceding `FROM` items. It is useful for per-row top-N lookups and set-returning calculations.

**Syntax:**

```sql
FROM parent p
CROSS JOIN LATERAL (
  SELECT ... WHERE child.parent_id = p.id
) x
```

**Example:**

```sql
SELECT c.CustomerID, o.OrderID, o.OrderDate
FROM Customer c
CROSS JOIN LATERAL (
    SELECT OrderID, OrderDate
    FROM Orders o
    WHERE o.CustomerID = c.CustomerID
    ORDER BY OrderDate DESC, OrderID DESC
    LIMIT 1
) o;
```

**Output:**

At most one latest order per customer; customers with no orders are omitted.

**Explanation:**

The lateral subquery executes with each outer customer as input. Use `LEFT JOIN LATERAL ... ON true` to retain customers without an order.

**Interview Tip:**

Compare a lateral top-N lookup with a window-function solution using representative data and indexes.

### Question 63: What is keyset pagination?
**Answer:**

Keyset (seek) pagination fetches the next page relative to the last observed ordering key rather than skipping a growing offset. It is efficient for deep pages and more stable under inserts when the key is unique and ordered.

**Syntax:**

```sql
WHERE (created_at, id) > (:last_created_at, :last_id)
ORDER BY created_at, id
LIMIT :page_size;
```

**Example:**

Fetch the next 50 orders after the last `(OrderDate, OrderID)` pair.

**Output:**

The next ordered page after the supplied cursor.

**Explanation:**

The cursor predicate seeks past the previously returned rows. The unique tie-breaker prevents ambiguous page boundaries.

**Interview Tip:**

Offset pagination remains useful for small pages and direct page numbers; choose based on consistency, navigation needs, and data size.

### Question 64: What is an upsert in PostgreSQL?
**Answer:**

An upsert inserts a row or handles a uniqueness conflict using `ON CONFLICT`. It can do nothing or update specified columns atomically with respect to the unique constraint.

**Syntax:**

```sql
INSERT INTO target (key, value)
VALUES (...)
ON CONFLICT (key)
DO UPDATE SET value = EXCLUDED.value;
```

**Example:**

```sql
INSERT INTO Product (ProductID, ProductName, UnitPrice)
VALUES (1, 'Keyboard', 82.00)
ON CONFLICT (ProductID)
DO UPDATE SET UnitPrice = EXCLUDED.UnitPrice;
```

**Output:**

The product is inserted if new; otherwise its unit price becomes 82.00.

**Explanation:**

The primary-key conflict selects the update branch. `EXCLUDED` refers to the proposed inserted row.

**Interview Tip:**

Upsert correctness depends on a unique constraint. Define whether updates should overwrite, merge, or reject conflicting values.

### Question 65: What is a deadlock, and how should an application handle it?
**Answer:**

A deadlock occurs when transactions wait on locks held by one another in a cycle. PostgreSQL detects deadlocks and aborts one transaction. Applications should keep transactions short, acquire resources in a consistent order, and safely retry transactions aborted for retryable errors.

**Syntax:**

There is no query that universally prevents deadlocks; transaction design and error handling are required.

**Example:**

Transaction A locks account 1 then 2 while transaction B locks account 2 then 1.

**Output:**

One transaction receives a deadlock error and must roll back.

**Explanation:**

Each transaction waits for a lock held by the other. Consistent lock ordering reduces cycles; retry logic restores the intended operation.

**Interview Tip:**

Retry the entire transaction, not only the failed statement, and use bounded backoff with idempotent application behavior.

### Question 66: What is a materialized view refresh?
**Answer:**

A materialized view stores query results. A normal refresh recomputes its contents; PostgreSQL's `REFRESH MATERIALIZED VIEW CONCURRENTLY` can allow reads during refresh but requires a qualifying unique index and has additional constraints.

**Syntax:**

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY view_name;
```

**Example:**

Refresh a daily sales summary after the ingestion pipeline completes.

**Output:**

The stored result reflects the source data visible to the refresh.

**Explanation:**

Refresh updates the persisted result rather than making every reader recompute the source query.

**Interview Tip:**

Discuss freshness SLA, refresh duration, lock behavior, and whether incremental maintenance is needed.

### Question 67: What is a window frame?
**Answer:**

A frame selects the rows considered by a window function for the current row. PostgreSQL supports `ROWS`, `RANGE`, and `GROUPS` frames with boundaries such as `UNBOUNDED PRECEDING`, `CURRENT ROW`, and offsets.

**Syntax:**

```sql
sum(amount) OVER (
  ORDER BY order_date
  ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)
```

**Example:**

The expression calculates a three-row moving sum.

**Output:**

Each row receives the sum for itself and up to two preceding ordered rows.

**Explanation:**

The frame is evaluated for every current row. `ROWS` counts physical ordered rows, whereas `RANGE` and `GROUPS` treat ordering values or peer groups differently.

**Interview Tip:**

Default frames can include peers; explicitly specify a frame for running totals and moving aggregates.

### Question 68: What is table partitioning?
**Answer:**

Partitioning divides one logical table into child tables based on a partition key, commonly by range, list, or hash. It can improve pruning and maintenance for suitable workloads but adds operational and modeling considerations.

**Syntax:**

```sql
CREATE TABLE event_log (
  event_id bigint,
  occurred_at timestamptz
) PARTITION BY RANGE (occurred_at);
```

**Example:**

Create monthly range partitions for a large time-series event table.

**Output:**

No query output; qualifying reads may scan only relevant partitions.

**Explanation:**

The planner prunes partitions when predicates constrain the partition key. Partitioning does not replace indexing or good query design.

**Interview Tip:**

Plan partition lifecycle, indexes, constraints, default partitions, and unique-key requirements before adopting it.

### Question 69: What is a SARGable predicate?
**Answer:**

A SARGable predicate can be used effectively as a search argument by an index or access method. Applying a function or cast to the indexed column often prevents a straightforward index range scan, though expression indexes and optimizer transformations may help.

**Syntax:**

Prefer a direct range:

```sql
WHERE created_at >= TIMESTAMPTZ '2025-01-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2025-02-01 00:00:00+00'
```

**Example:**

Prefer a timestamp range over `date_trunc('month', created_at) = ...` for a normal index on `created_at`.

**Output:**

Same logical set for the stated month; plan depends on data and indexes.

**Explanation:**

The range expresses contiguous index bounds directly. A function-based predicate may require evaluating each row unless an appropriate expression index exists.

**Interview Tip:**

Always verify with `EXPLAIN`; a technically SARGable predicate does not guarantee index use or a faster plan.

### Question 70: How do you prevent SQL injection?
**Answer:**

Use parameterized statements and bind values separately from SQL text. For dynamic identifiers that cannot be bound as values, validate against an allowlist and use the database driver's safe identifier-quoting facility.

**Syntax:**

```sql
SELECT * FROM Employee WHERE EmployeeID = $1;
```

**Example:**

Pass the employee ID as a driver parameter rather than concatenating user input into the SQL string.

**Output:**

The database treats the supplied input as a value, not executable SQL syntax.

**Explanation:**

Prepared statements separate query structure from data. This prevents a value from changing the intended statement grammar.

**Interview Tip:**

Parameterized queries do not make dynamic table or column names safe; identifiers need separate validation and quoting.

## 40. Frequently Asked SQL Interview Questions

### Question 71: What is the logical order of SQL query processing?
**Answer:**

A useful conceptual order is `FROM`/`JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `DISTINCT`, `ORDER BY`, then `LIMIT`/`OFFSET`. Implementations may optimize and reorder operations while preserving semantics.

**Syntax:**

```sql
SELECT ...
FROM ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...
LIMIT ...;
```

**Example:**

A `WHERE` clause cannot normally filter on an aggregate alias computed in the same select list; use `HAVING` or a subquery.

**Output:**

Rows filtered and grouped before final projection and ordering.

**Explanation:**

The order explains why aggregate filtering occurs in `HAVING` and why aliases are not generally available to `WHERE`.

**Interview Tip:**

Call this the logical processing order, not necessarily the physical execution order.

### Question 72: What is the difference between `CHAR`, `VARCHAR`, and `TEXT`?
**Answer:**

`CHAR(n)` is fixed-width in SQL semantics and may pad values; `VARCHAR(n)` limits maximum length; `TEXT` stores variable-length text without a declared maximum in PostgreSQL. Exact storage and comparison behavior vary by engine.

**Syntax:**

```sql
name varchar(100)
```

**Example:**

Use `varchar(100)` when 100 characters is a real validation rule; otherwise PostgreSQL `text` is often appropriate.

**Output:**

Data is stored as text subject to the selected type's constraints.

**Explanation:**

The declared type communicates and may enforce a business limit. It does not automatically validate encoding, format, or semantic correctness.

**Interview Tip:**

Avoid choosing types only from presumed performance differences; measure and model the domain.

### Question 73: What is the difference between `COUNT(*)` and `COUNT(column)`?
**Answer:**

`COUNT(*)` counts every row in the group. `COUNT(column)` counts only rows where that expression is not null.

**Syntax:**

```sql
SELECT count(*), count(City) FROM Customer;
```

**Example:**

The seed data has four customers but only three non-null cities.

**Output:**

| count | count |
|---:|---:|
| 4 | 3 |

**Explanation:**

The null city does not contribute to `COUNT(City)`, but its row contributes to `COUNT(*)`.

**Interview Tip:**

Use a meaningful non-nullable key in outer-join counts to avoid counting the null-extended row.

### Question 74: What is the difference between `WHERE` and `ON` in a join?
**Answer:**

`ON` defines which row pairs match. `WHERE` filters the joined result. Their placement matters for outer joins because filtering a null-extended row in `WHERE` can remove it.

**Syntax:**

```sql
LEFT JOIN Orders o
  ON o.CustomerID = c.CustomerID
 AND o.Amount > 100
```

**Example:**

This keeps every customer and attaches only orders above 100.

**Output:**

Customers with no qualifying order remain with null order columns.

**Explanation:**

The amount condition participates in matching. Moving it to `WHERE` would discard customers without a qualifying order.

**Interview Tip:**

When using outer joins, state whether right-side filters should restrict matches or remove left-side rows.

### Question 75: What is a candidate key?
**Answer:**

A candidate key is a minimal set of attributes that uniquely identifies a row. One candidate key is selected as the primary key; other candidate keys can be enforced with `UNIQUE` constraints.

**Syntax:**

```sql
email text UNIQUE NOT NULL
```

**Example:**

An employee may have a surrogate `EmployeeID` primary key and a unique business email candidate key.

**Output:**

The database rejects duplicate non-null emails.

**Explanation:**

The surrogate key identifies the row independently of mutable business attributes; uniqueness on email enforces the alternate key rule.

**Interview Tip:**

In PostgreSQL, ordinary unique constraints allow multiple nulls by default; use `NOT NULL` or `NULLS NOT DISTINCT` when needed.

### Question 76: What is a composite key?
**Answer:**

A composite key uses multiple columns together to uniquely identify a row. It is appropriate when uniqueness belongs to a combination, such as `(OrderID, LineNumber)`.

**Syntax:**

```sql
PRIMARY KEY (OrderID, LineNumber)
```

**Example:**

An order can contain line 1 and line 2, but line number must be unique within that order.

**Output:**

Duplicate line numbers within the same order are rejected; the same line number in another order is allowed.

**Explanation:**

Uniqueness applies to the pair, not either column independently.

**Interview Tip:**

Consider how composite keys affect foreign keys, index size, and application joins.

### Question 77: What is referential integrity?
**Answer:**

Referential integrity ensures that references between related tables remain valid, typically through foreign keys. Actions such as `ON DELETE CASCADE`, `RESTRICT`, or `SET NULL` define how parent changes affect dependent rows.

**Syntax:**

```sql
FOREIGN KEY (DepartmentID)
REFERENCES Department(DepartmentID)
ON DELETE RESTRICT
```

**Example:**

The database prevents deleting a department that still has employees.

**Output:**

The delete fails until dependent employees are reassigned or removed.

**Explanation:**

The foreign key verifies referenced values and applies its configured action on parent changes.

**Interview Tip:**

Choose cascading behavior carefully; a cascade can delete a large dependent graph.

### Question 78: What is a schema migration?
**Answer:**

A schema migration is a versioned change to database structure or data, applied in a controlled and repeatable order. Safe migrations consider application compatibility, locking, backfills, rollback strategy, and deployment sequencing.

**Syntax:**

```sql
ALTER TABLE Employee ADD COLUMN WorkEmail text;
```

**Example:**

Add a nullable column, deploy code that populates it, backfill in batches, then add a constraint after validating data.

**Output:**

The database evolves while the application remains available according to the migration plan.

**Explanation:**

Separating structural change, code rollout, backfill, and validation reduces long locks and incompatible releases.

**Interview Tip:**

Treat production migrations as operational changes with monitoring and recovery, not just SQL scripts.

### Question 79: What is a sequence in PostgreSQL?
**Answer:**

A sequence is a database object that generates numeric values, commonly for surrogate keys. `GENERATED ... AS IDENTITY` is the SQL-standard column feature backed by a sequence in PostgreSQL.

**Syntax:**

```sql
id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

**Example:**

Insert a row without specifying `id`; PostgreSQL generates it.

**Output:**

The inserted row receives a generated identity value.

**Explanation:**

Identity generation avoids manual key allocation. Sequence values are not gapless and may be consumed even if a transaction rolls back.

**Interview Tip:**

Never promise contiguous IDs; sequences are designed for concurrency and uniqueness, not accounting numbers.

### Question 80: What is the difference between `NOW()` and `CURRENT_DATE`?
**Answer:**

In PostgreSQL, `now()` returns the transaction start timestamp (`timestamptz`), while `CURRENT_DATE` returns the current date in the session time zone. `clock_timestamp()` returns wall-clock time at the moment it is called.

**Syntax:**

```sql
SELECT now(), current_date, clock_timestamp();
```

**Example:**

Multiple calls to `now()` in one transaction return the same transaction timestamp.

**Output:**

The columns show an instant, a date, and a changing wall-clock timestamp.

**Explanation:**

The functions differ in data type, time-zone interpretation, and stability within a transaction.

**Interview Tip:**

Use the function whose time semantics match the business event; do not confuse transaction time with actual current wall time.

### Question 81: What is a correlated subquery?
**Answer:**

A correlated subquery references columns from the outer query. It expresses per-row checks or calculations, although the optimizer may transform it into a join or other plan.

**Syntax:**

```sql
SELECT ...
FROM outer_table o
WHERE EXISTS (SELECT 1 FROM inner_table i WHERE i.key = o.key);
```

**Example:**

Find customers for whom an order exists by matching the inner order's customer key to the outer customer.

**Output:**

Each qualifying customer appears once when using `EXISTS`.

**Explanation:**

The subquery's condition depends on the current outer row.

**Interview Tip:**

Correlation is a logical dependency, not proof the engine literally reruns the inner query from scratch.

### Question 82: What is a semi-join?
**Answer:**

A semi-join returns rows from one side when a match exists on the other side, without returning columns from the matching side or multiplying rows for multiple matches. `EXISTS` is a common SQL expression of this logic.

**Syntax:**

```sql
SELECT c.*
FROM Customer c
WHERE EXISTS (
    SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
);
```

**Example:**

A customer with five orders still appears once.

**Output:**

Customers 101, 102, and 103.

**Explanation:**

The predicate tests membership, rather than producing a row for each matching order.

**Interview Tip:**

Use a normal join when child rows or child aggregates are needed; use `EXISTS` when only existence matters.

### Question 83: What is an anti-join?
**Answer:**

An anti-join returns rows from one relation that have no matching row in another. Common formulations are `NOT EXISTS` and `LEFT JOIN ... IS NULL`.

**Syntax:**

```sql
SELECT c.*
FROM Customer c
WHERE NOT EXISTS (
  SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
);
```

**Example:**

This returns customers with no orders.

**Output:**

Customer 104 in the shared data.

**Explanation:**

The correlated subquery tests that no matching order exists.

**Interview Tip:**

Avoid `NOT IN` if the inner query can return null.

### Question 84: What does `DISTINCT` do?
**Answer:**

`DISTINCT` removes duplicate rows from the selected output columns. It does not choose a meaningful representative row when non-selected attributes differ.

**Syntax:**

```sql
SELECT DISTINCT DepartmentID FROM Employee;
```

**Example:**

The query returns each department ID represented in `Employee` once.

**Output:**

`10, 20, 30` (order unspecified without `ORDER BY`).

**Explanation:**

Duplicate elimination is based on the complete selected row, including all projected expressions.

**Interview Tip:**

Do not use `DISTINCT` to hide a join multiplication bug; verify the join keys and intended grain.

### Question 85: What is `COALESCE`?
**Answer:**

`COALESCE` returns the first non-null expression from its arguments. Arguments must be convertible to a common type.

**Syntax:**

```sql
COALESCE(value_1, value_2, fallback)
```

**Example:**

```sql
SELECT coalesce(City, 'Unknown') FROM Customer;
```

**Output:**

The missing city is displayed as `Unknown`.

**Explanation:**

The expression returns the first argument that is not null; it does not update the stored row.

**Interview Tip:**

The fallback may affect downstream meaning. Keep “unknown” distinct from “not applicable” when the domain requires it.

### Question 86: What is a check constraint?
**Answer:**

A `CHECK` constraint requires its condition not to be false for a row. Because unknown is not false, a nullable column may pass a check unless `NOT NULL` is also specified.

**Syntax:**

```sql
CHECK (Quantity > 0)
```

**Example:**

Use `Quantity integer NOT NULL CHECK (Quantity > 0)` to require a positive quantity.

**Output:**

Zero and negative quantities are rejected; null is rejected by `NOT NULL`.

**Explanation:**

The check validates the domain rule at write time. `NOT NULL` covers the separate nullability requirement.

**Interview Tip:**

Use `CHECK` for row-local rules; cross-row or cross-table invariants generally require a different design.

### Question 87: What is the difference between `UNIQUE` and `PRIMARY KEY`?
**Answer:**

A primary key is the chosen row identifier and implies uniqueness and non-nullability. A table can have one primary key but multiple unique constraints. PostgreSQL unique constraints allow multiple nulls by default.

**Syntax:**

```sql
PRIMARY KEY (id)
UNIQUE (email)
```

**Example:**

`EmployeeID` can be the primary key and `WorkEmail` an alternate unique key.

**Output:**

Duplicate employee IDs or duplicate non-null emails are rejected.

**Explanation:**

Both constraints enforce uniqueness, but primary key also identifies the table's principal key and disallows nulls.

**Interview Tip:**

If null values must also be treated as duplicates in PostgreSQL, consider `UNIQUE NULLS NOT DISTINCT` where supported.

### Question 88: What is a savepoint?
**Answer:**

A savepoint marks a point inside a transaction to which the transaction can partially roll back without discarding earlier work.

**Syntax:**

```sql
BEGIN;
SAVEPOINT before_optional_step;
-- work
ROLLBACK TO SAVEPOINT before_optional_step;
COMMIT;
```

**Example:**

A batch transaction can undo an optional sub-operation while retaining earlier valid changes.

**Output:**

Changes after the savepoint are undone; earlier transaction work remains pending.

**Explanation:**

The transaction continues after rolling back to a savepoint and can later commit.

**Interview Tip:**

Savepoints do not replace clear transaction boundaries or error handling in the application.

### Question 89: What is optimistic concurrency control?
**Answer:**

Optimistic concurrency control allows work to proceed without locking the row up front, then detects conflicting updates using a version or timestamp predicate. A failed match means the row changed since it was read.

**Syntax:**

```sql
UPDATE document
SET body = $1, version = version + 1
WHERE id = $2 AND version = $3;
```

**Example:**

If the update affects zero rows, the client's version is stale and the application can report a conflict or reload.

**Output:**

One row updated on success; zero rows on version mismatch.

**Explanation:**

The version predicate ensures the write applies only to the state the client previously observed.

**Interview Tip:**

Check affected-row counts; otherwise a lost update may be silently presented as success.

### Question 90: What does `ON DELETE CASCADE` do?
**Answer:**

It automatically deletes referencing child rows when a referenced parent row is deleted. This maintains referential integrity but can propagate through many tables.

**Syntax:**

```sql
FOREIGN KEY (OrderID) REFERENCES Orders(OrderID) ON DELETE CASCADE
```

**Example:**

Deleting an order also deletes its order-line rows when the foreign key is configured to cascade.

**Output:**

Parent and dependent rows are removed in the same statement/transaction.

**Explanation:**

The referential action handles dependent rows as part of the parent deletion.

**Interview Tip:**

Use cascade only when child lifecycle is truly dependent on the parent and the blast radius is understood.

### Question 91: What is a database dead tuple in PostgreSQL?
**Answer:**

Under PostgreSQL MVCC, updates and deletes can leave old row versions that are no longer visible to current transactions. Vacuum reclaims or makes space reusable; autovacuum manages this routinely.

**Syntax:**

No direct SQL syntax is needed for routine autovacuum; maintenance settings and monitoring are operational concerns.

**Example:**

A frequently updated table may need appropriate autovacuum thresholds and monitoring.

**Output:**

No direct query output; inspect PostgreSQL statistics and maintenance activity.

**Explanation:**

MVCC preserves versions for concurrent snapshots. Cleanup is safe after no active transaction needs the old version.

**Interview Tip:**

Long-running transactions can delay cleanup and contribute to table bloat; investigate transaction age as well as vacuum settings.

### Question 92: What is a bitmap index scan in PostgreSQL?
**Answer:**

A bitmap scan combines row locations from one or more indexes, then visits table pages in a more efficient order. It is useful when multiple predicates select a moderate fraction of rows.

**Syntax:**

No direct syntax; inspect with `EXPLAIN`.

**Example:**

A query filtering by both department and salary may use bitmap index scans on separate indexes and combine them.

**Output:**

A plan may show `Bitmap Index Scan` and `Bitmap Heap Scan`.

**Explanation:**

The bitmap records matching tuple locations, reducing random heap access compared with separate row-at-a-time scans.

**Interview Tip:**

Plan operators are evidence, not a goal. A sequential scan may still be faster for broad result sets.

### Question 93: What is selectivity?
**Answer:**

Selectivity describes how much a predicate narrows a dataset. A highly selective predicate matches few rows; low selectivity matches many. Selectivity influences the optimizer's choice of scan and join strategies.

**Syntax:**

No standalone syntax; inspect actual and estimated row counts in the plan.

**Example:**

Filtering by a unique `EmployeeID` is highly selective; filtering by a boolean column where most values are true may not be.

**Output:**

A percentage or estimated count of matching rows, depending on context.

**Explanation:**

The planner estimates how many rows survive predicates using statistics and uses that estimate to compare plans.

**Interview Tip:**

Skewed distributions can make global statistics misleading; inspect estimates for the actual parameter values.

### Question 94: What is a correlated update?
**Answer:**

A correlated update uses a subquery or `FROM` source to derive values for each target row. Ensure the source produces at most one matching row per target, or the result may be ambiguous.

**Syntax:**

```sql
UPDATE target t
SET value = s.value
FROM source s
WHERE s.key = t.key;
```

**Example:**

Update a department summary from an aggregate table built with one row per department.

**Output:**

Matching target rows are updated.

**Explanation:**

The join condition associates source values with target rows. The source's key uniqueness is important.

**Interview Tip:**

Preview the source query and check row counts before running a large update.

### Question 95: What is a common table expression's scope?
**Answer:**

A CTE is visible only to the single statement immediately following its `WITH` clause. It is not a persistent object and cannot be referenced by later statements unless materialized separately.

**Syntax:**

```sql
WITH x AS (SELECT 1 AS n)
SELECT n FROM x;
```

**Example:**

A second independent statement cannot refer to `x`.

**Output:**

The statement returns `1`; the CTE ceases to exist after the statement.

**Explanation:**

The CTE provides a statement-local name for a query expression.

**Interview Tip:**

Use a temporary table when the result must be reused across multiple statements.

### Question 96: What does `RETURNING` do in PostgreSQL?
**Answer:**

`RETURNING` returns values from rows modified by `INSERT`, `UPDATE`, `DELETE`, or `MERGE`, avoiding an extra query to retrieve affected values.

**Syntax:**

```sql
INSERT INTO table_name (...) VALUES (...)
RETURNING id;
```

**Example:**

```sql
UPDATE Employee
SET Salary = Salary + 1000
WHERE EmployeeID = 2
RETURNING EmployeeID, Salary;
```

**Output:**

The updated employee ID and salary.

**Explanation:**

The statement returns data from the rows it changed, subject to the statement's transaction outcome.

**Interview Tip:**

`RETURNING` is especially useful for generated identity values and atomic write-then-read workflows.

### Question 97: What is `NULLS FIRST` or `NULLS LAST`?
**Answer:**

These `ORDER BY` modifiers specify where null values appear in a sort. PostgreSQL defaults to nulls first for descending order and nulls last for ascending order.

**Syntax:**

```sql
ORDER BY Salary DESC NULLS LAST
```

**Example:**

Sort employees by salary descending but place unknown salaries at the end.

**Output:**

Known salary rows first, null salary rows last.

**Explanation:**

The modifier makes null ordering explicit rather than relying on defaults.

**Interview Tip:**

Specify null ordering for pagination and ranking when nullable sort keys are possible.

### Question 98: What is `FILTER` on an aggregate?
**Answer:**

The aggregate `FILTER (WHERE ...)` clause applies a condition to one aggregate without filtering rows used by other aggregates in the same query.

**Syntax:**

```sql
count(*) FILTER (WHERE condition)
```

**Example:**

```sql
SELECT DepartmentID,
       count(*) AS all_employees,
       count(*) FILTER (WHERE Salary >= 100000) AS high_earners
FROM Employee
GROUP BY DepartmentID;
```

**Output:**

One row per department with total and high-earner counts.

**Explanation:**

Each aggregate independently considers only rows matching its filter, while the group remains intact.

**Interview Tip:**

Conditional aggregation with `FILTER` is often clearer than multiple joins or nested `CASE` expressions.

### Question 99: What is `DISTINCT ON` in PostgreSQL?
**Answer:**

`DISTINCT ON` is a PostgreSQL extension that keeps the first row in each group of specified expressions. `ORDER BY` determines which row is first and must begin with the `DISTINCT ON` expressions.

**Syntax:**

```sql
SELECT DISTINCT ON (CustomerID) ...
FROM Orders
ORDER BY CustomerID, OrderDate DESC, OrderID DESC;
```

**Example:**

Return the latest order per customer.

**Output:**

One latest order row per customer.

**Explanation:**

Rows are ordered within each customer group, and the first row is retained.

**Interview Tip:**

This is concise PostgreSQL-specific syntax; window functions are more portable and make tie handling explicit.

### Question 100: What is the difference between a logical and physical data model?
**Answer:**

A logical model describes entities, attributes, relationships, and business constraints independent of storage choices. A physical model maps that design to a particular database's tables, types, indexes, partitions, and deployment details.

**Syntax:**

No single SQL statement; the physical model is implemented through DDL and operational configuration.

**Example:**

The logical model defines an order with line items; the PostgreSQL physical model chooses `bigint` keys, `numeric` amounts, indexes, and possible date partitioning.

**Output:**

A documented design and its concrete database implementation.

**Explanation:**

Separating logical intent from physical choices makes design review clearer and implementation adaptable.

**Interview Tip:**

Explain why a physical decision supports the workload rather than presenting it as a purely theoretical rule.

## Top 50 Most Frequently Asked SQL Interview Questions

Use these as rapid-fire oral revision prompts; detailed explanations are in the numbered questions above.

1. What is SQL? — [Q1](#question-1-what-is-sql)
2. What are tables, rows, columns, and schemas? — [Q2](#question-2-what-are-rows-columns-tables-and-schemas)
3. What is a relational database? — [Q3](#question-3-what-is-a-relational-database-and-what-is-a-relation)
4. How do you choose data types? — [Q4](#question-4-how-do-you-choose-sql-data-types)
5. Explain DDL, DML, DQL, DCL, and TCL. — [Q5](#question-5-what-are-ddl-dml-dql-dcl-and-tcl)
6. What are constraints? — [Q6](#question-6-what-are-sql-constraints)
7. Explain primary and foreign keys. — [Q7](#question-7-what-are-primary-and-foreign-keys)
8. What are SQL operators and three-valued logic? — [Q8](#question-8-which-sql-operators-are-commonly-used)
9. Scalar versus aggregate functions? — [Q9](#question-9-what-is-the-difference-between-scalar-and-aggregate-functions)
10. How do aggregates treat nulls? — [Q10](#question-10-how-do-aggregate-functions-treat-null)
11. Which string functions are common? — [Q11](#question-11-which-string-functions-are-useful-in-postgresql)
12. How should date ranges be written? — [Q12](#question-12-how-do-you-query-date-and-time-values-safely)
13. Explain join types. — [Q13](#question-13-what-are-the-main-join-types)
14. What is a correlated subquery? — [Q14](#question-14-what-is-a-subquery-and-when-is-it-correlated)
15. What is a CTE? — [Q15](#question-15-what-is-a-cte)
16. View versus materialized view? — [Q16](#question-16-what-is-a-view-and-how-is-it-different-from-a-materialized-view)
17. Why use indexes? — [Q17](#question-17-what-is-an-index-and-what-are-its-trade-offs)
18. Stored procedure versus function? — [Q18](#question-18-what-is-a-stored-procedure)
19. PostgreSQL function versus procedure? — [Q19](#question-19-how-does-a-postgresql-function-differ-from-a-procedure)
20. What is a trigger? — [Q20](#question-20-what-is-a-trigger)
21. What is a window function? — [Q21](#question-21-what-is-a-window-function)
22. Compare ranking functions. — [Q22](#question-22-how-do-row_number-rank-and-dense_rank-differ)
23. How does `CASE` work? — [Q23](#question-23-how-does-a-case-expression-work)
24. `WHERE` versus `HAVING`? — [Q24](#question-24-what-is-the-difference-between-where-and-having)
25. `UNION` versus `UNION ALL`? — [Q25](#question-25-how-do-union-and-union-all-differ)
26. `DELETE` versus `TRUNCATE` versus `DROP`? — [Q26](#question-26-how-do-delete-truncate-and-drop-differ)
27. What is normalization? — [Q27](#question-27-what-are-normalization-and-denormalization)
28. Explain ACID. — [Q28](#question-28-what-are-the-acid-properties)
29. What does an optimizer do? — [Q29](#question-29-what-does-a-query-optimizer-do)
30. How do you tune a query? — [Q30](#question-30-what-is-a-disciplined-sql-tuning-process)
31. What is a temporary table? — [Q31](#question-31-what-is-a-temporary-table)
32. How does a recursive CTE work? — [Q32](#question-32-how-does-a-recursive-cte-work)
33. When should you use `EXISTS`? — [Q33](#question-33-when-should-you-use-exists)
34. What is the `NOT IN` null trap? — [Q34](#question-34-what-is-the-null-trap-with-not-in)
35. How do you handle nulls? — [Q35](#question-35-how-do-you-test-and-replace-null-values)
36. How do database permissions work? — [Q36](#question-36-how-do-sql-permissions-work)
37. How do you define a reliable business metric? — [Q37](#question-37-how-would-you-make-a-daily-sales-report-reliable)
38. What should you clarify before coding? — [Q38](#question-38-what-should-you-clarify-before-writing-an-interview-query)
39. Find the second-highest salary. — [Q39](#question-39-find-the-second-highest-distinct-salary)
40. Find the nth-highest salary. — [Q40](#question-40-find-the-nth-highest-distinct-salary)
41. Find duplicate records. — [Q41](#question-41-find-duplicate-employee-names)
42. Delete duplicates safely. — [Q42](#question-42-delete-duplicate-records-while-retaining-one)
43. Above-department-average salaries? — [Q43](#question-43-find-employees-earning-more-than-their-department-average)
44. Employees hired in the last 30 days? — [Q44](#question-44-find-employees-who-joined-in-the-last-30-days)
45. Highest salary per department? — [Q45](#question-45-find-the-highest-paid-employee-in-each-department)
46. Employees without managers? — [Q46](#question-46-find-employees-without-a-manager)
47. Departments over a headcount threshold? — [Q47](#question-47-find-departments-with-more-than-five-employees)
48. Consecutive login dates? — [Q48](#question-48-find-consecutive-login-dates)
49. Running total? — [Q49](#question-49-calculate-a-running-total)
50. Monthly cumulative revenue? — [Q50](#question-50-calculate-cumulative-monthly-sales)

## Top 25 SQL Query-Based Interview Questions

Questions 1–18 are fully worked in section 38. The final seven are revision prompts to solve with the shared schema or an explicitly stated extension.

1. Second-highest distinct salary — [Q39](#question-39-find-the-second-highest-distinct-salary)
2. Nth-highest distinct salary — [Q40](#question-40-find-the-nth-highest-distinct-salary)
3. Find duplicate business keys — [Q41](#question-41-find-duplicate-employee-names)
4. Delete duplicates and retain one row — [Q42](#question-42-delete-duplicate-records-while-retaining-one)
5. Employees above department average — [Q43](#question-43-find-employees-earning-more-than-their-department-average)
6. Employees hired in the last 30 days — [Q44](#question-44-find-employees-who-joined-in-the-last-30-days)
7. Highest-paid employee(s) by department — [Q45](#question-45-find-the-highest-paid-employee-in-each-department)
8. Employees with no manager — [Q46](#question-46-find-employees-without-a-manager)
9. Departments with more than five employees — [Q47](#question-47-find-departments-with-more-than-five-employees)
10. Consecutive user login dates — [Q48](#question-48-find-consecutive-login-dates)
11. Customer running totals — [Q49](#question-49-calculate-a-running-total)
12. Cumulative monthly sales — [Q50](#question-50-calculate-cumulative-monthly-sales)
13. Top three distinct salaries per department — [Q51](#question-51-find-the-top-three-salaries-in-each-department)
14. Missing numbers in a range — [Q52](#question-52-find-missing-numbers-in-a-sequence)
15. Employees sharing a salary — [Q53](#question-53-find-employees-earning-the-same-salary)
16. Month-over-month growth — [Q54](#question-54-calculate-month-over-month-sales-growth)
17. Customers with no orders — [Q55](#question-55-find-customers-who-never-placed-an-order)
18. Latest order per customer — [Q56](#question-56-find-the-latest-record-for-each-customer)
19. Change from prior salary-history record — [Q57](#question-57-find-the-difference-between-current-and-previous-salaries)
20. Hierarchical employee traversal — [Q58](#question-58-build-an-employee-manager-hierarchy)
21. Find top N products by revenue; clarify tie behavior and date range.
22. Detect overlapping effective-date intervals; define whether endpoints are inclusive.
23. Calculate a rolling seven-day average; generate missing calendar days first if required.
24. Find customers whose spend exceeds the customer average; define the comparison period.
25. Pivot monthly category totals into columns; confirm target database and output shape.

## Top 20 Advanced SQL Interview Questions

Use these as advanced discussion prompts; question references contain explanations and examples.

1. Isolation levels and serialization failures — [Q59](#question-59-what-is-transaction-isolation-and-what-anomalies-can-occur)
2. Covering indexes and visibility maps — [Q60](#question-60-what-is-a-covering-index)
3. Partial indexes and predicate implication — [Q61](#question-61-what-is-a-partial-index)
4. `LATERAL` and per-row top-N queries — [Q62](#question-62-what-is-a-lateral-join)
5. Keyset versus offset pagination — [Q63](#question-63-what-is-keyset-pagination)
6. Atomic upsert semantics — [Q64](#question-64-what-is-an-upsert-in-postgresql)
7. Deadlock prevention and retry — [Q65](#question-65-what-is-a-deadlock-and-how-should-an-application-handle-it)
8. Materialized view freshness — [Q66](#question-66-what-is-a-materialized-view-refresh)
9. Window frames and peer groups — [Q67](#question-67-what-is-a-window-frame)
10. Partition pruning and lifecycle — [Q68](#question-68-what-is-table-partitioning)
11. SARGability and expression indexes — [Q69](#question-69-what-is-a-sargable-predicate)
12. SQL injection and identifier safety — [Q70](#question-70-how-do-you-prevent-sql-injection)
13. MVCC dead tuples and vacuum — [Q91](#question-91-what-is-a-database-dead-tuple-in-postgresql)
14. Selectivity and skew — [Q93](#question-93-what-is-selectivity)
15. Optimistic concurrency with version columns — [Q89](#question-89-what-is-optimistic-concurrency-control)
16. Safe schema migration sequencing — [Q78](#question-78-what-is-a-schema-migration)
17. `DISTINCT ON` versus window ranking — [Q99](#question-99-what-is-distinct-on-in-postgresql)
18. Aggregate `FILTER` — [Q98](#question-98-what-is-filter-on-an-aggregate)
19. Row-level locking and lock order — [Q65](#question-65-what-is-a-deadlock-and-how-should-an-application-handle-it)
20. Logical versus physical modeling — [Q100](#question-100-what-is-the-difference-between-a-logical-and-physical-data-model)

## SQL Interview Preparation Checklist

- Explain the table grain, key choices, nullability, and relationships before writing queries.
- Be comfortable with filtering, joins, grouping, aggregate functions, and set operations.
- Know how duplicates and ties affect ranking and deduplication.
- Practice `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, and running windows.
- Understand null logic, especially `NOT IN`, outer joins, and aggregate counts.
- Write date filters as explicit half-open ranges and state the time zone.
- Read a PostgreSQL execution plan; distinguish estimates from actual row counts.
- Consider correctness, indexes, write overhead, concurrency, and data growth together.
- Use transactions and verify row counts for destructive or bulk changes.
- Parameterize application SQL; use least-privilege database roles.
- State assumptions, edge cases, and tie behavior during interviews.
- Test solutions on empty inputs, nulls, duplicates, ties, and boundary dates.

## Important SQL Syntax Cheat Sheet

```sql
-- Read and filter
SELECT columns
FROM table_name
WHERE predicate
ORDER BY sort_column
LIMIT 20 OFFSET 0;

-- Join and aggregate
SELECT d.DepartmentName, count(e.EmployeeID) AS employee_count
FROM Department d
LEFT JOIN Employee e USING (DepartmentID)
GROUP BY d.DepartmentID, d.DepartmentName
HAVING count(e.EmployeeID) > 0;

-- CTE and window function
WITH ranked AS (
  SELECT e.*,
         row_number() OVER (
           PARTITION BY DepartmentID ORDER BY Salary DESC, EmployeeID
         ) AS rn
  FROM Employee e
)
SELECT * FROM ranked WHERE rn <= 3;

-- Insert, update, and delete
INSERT INTO table_name (column_a, column_b) VALUES ($1, $2);
UPDATE table_name SET column_a = $1 WHERE id = $2 RETURNING *;
DELETE FROM table_name WHERE id = $1 RETURNING *;

-- PostgreSQL upsert
INSERT INTO table_name (id, value) VALUES ($1, $2)
ON CONFLICT (id) DO UPDATE SET value = EXCLUDED.value;

-- Transaction and plan
BEGIN;
-- statements
COMMIT; -- or ROLLBACK
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
```

**Dialect notes**

- **PostgreSQL:** `LIMIT`, `ILIKE`, `DISTINCT ON`, `RETURNING`, `ON CONFLICT`, `generate_series`, and `timestamptz` are shown in this guide.
- **SQL Server:** Common alternatives include `TOP` or `OFFSET ... FETCH`, `IDENTITY`, `GETDATE()`/`SYSDATETIME()`, and `MERGE` (with careful concurrency review).
- **MySQL:** Common alternatives include `LIMIT`, `AUTO_INCREMENT`, `DATE_ADD`, and `ON DUPLICATE KEY UPDATE`. `EXPLAIN ANALYZE` availability depends on version.
- **Oracle:** Common alternatives include `FETCH FIRST`, identity columns or sequences, `SYSDATE`/`SYSTIMESTAMP`, and `MERGE`.

Do not copy syntax between engines without checking the target version's documentation.

## Final Interview Preparation Tips

1. Confirm assumptions before coding: expected grain, duplicates, ties, nulls, date boundaries, and empty results.
2. Start with a correct, readable solution; optimize only after explaining why it is needed.
3. Use meaningful aliases and explicit join predicates. Avoid `SELECT *` in production-facing queries.
4. Walk through one normal case and one edge case by hand.
5. Explain the result shape and why it has no unintended duplicate rows.
6. For performance answers, cite the execution plan and measurements rather than promising an index will help.
7. For data modifications, preview affected rows, use a transaction where appropriate, and verify affected-row counts.
8. State dialect-specific syntax clearly and offer a portable alternative when useful.

## About the author

**SQL Interview Preparation**  
By Ashish Zope  
The Data Engineer

Instagram: @decode.dataengineer  
LinkedIn: [https://www.linkedin.com/in/ashish-zope-627628169/](https://www.linkedin.com/in/ashish-zope-627628169/)
