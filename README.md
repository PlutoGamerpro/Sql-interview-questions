# SQL Interview Questions and Answers With Examples and Results

This Markdown file contains simple SQL interview answers.  
For every question, there is either a SQL example with an expected result table, or a clear example showing what happens in the database.

---

## Sample Database Used in Many Examples

### Employees

| EmployeeID | Name  | DepartmentID | Department | Salary | ManagerID | HireDate   |
|---:|---|---:|---|---:|---:|---|
| 1 | Anna  | 1 | Sales | 50000 | NULL | 2023-01-10 |
| 2 | John  | 1 | Sales | 60000 | 1 | 2023-02-15 |
| 3 | Mike  | 2 | IT    | 70000 | 1 | 2023-03-20 |
| 4 | Sarah | 2 | IT    | 80000 | 3 | 2023-04-25 |
| 5 | Tom   | 2 | IT    | 45000 | 3 | 2023-05-05 |
| 6 | Emma  | 3 | HR    | 60000 | 1 | 2023-06-12 |

### Departments

| DepartmentID | DepartmentName |
|---:|---|
| 1 | Sales |
| 2 | IT |
| 3 | HR |
| 4 | Finance |

---

# 1. Explain Order of Execution of SQL

SQL is written in one order, but the database executes it in a different logical order.

## Query

```sql
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employees
WHERE Salary > 50000
GROUP BY Department
HAVING COUNT(*) >= 2
ORDER BY TotalEmployees DESC;
```

## Execution Order

| Step | Clause | What it does |
|---:|---|---|
| 1 | `FROM` | Chooses the table |
| 2 | `WHERE` | Filters rows |
| 3 | `GROUP BY` | Groups rows |
| 4 | `HAVING` | Filters groups |
| 5 | `SELECT` | Chooses columns to display |
| 6 | `ORDER BY` | Sorts the result |

## Result

| Department | TotalEmployees |
|---|---:|
| IT | 2 |

## Mermaid Diagram

```mermaid
flowchart TD
    A[FROM Employees] --> B[WHERE Salary greater than 50000]
    B --> C[GROUP BY Department]
    C --> D[HAVING Count greater than or equal to 2]
    D --> E[SELECT Department and Count]
    E --> F[ORDER BY TotalEmployees DESC]
```

---

# 2. What Is Difference Between WHERE and HAVING?

`WHERE` filters individual rows before grouping.  
`HAVING` filters groups after `GROUP BY`.

## WHERE Query

```sql
SELECT Name, Department, Salary
FROM Employees
WHERE Salary > 60000;
```

## WHERE Result

| Name | Department | Salary |
|---|---|---:|
| Mike | IT | 70000 |
| Sarah | IT | 80000 |

## HAVING Query

```sql
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY Department
HAVING COUNT(*) > 1;
```

## HAVING Result

| Department | TotalEmployees |
|---|---:|
| IT | 3 |
| Sales | 2 |

## Main Difference

| WHERE | HAVING |
|---|---|
| Filters rows | Filters groups |
| Runs before `GROUP BY` | Runs after `GROUP BY` |
| Example: salary greater than 60000 | Example: departments with more than 1 employee |

```mermaid
flowchart LR
    A[Table rows] --> B[WHERE filters rows]
    B --> C[GROUP BY creates groups]
    C --> D[HAVING filters groups]
```

---

# 3. What Is the Use of GROUP BY?

`GROUP BY` groups rows that have the same value. It is normally used with aggregate functions like `COUNT()`, `SUM()`, `AVG()`, `MIN()`, and `MAX()`.

## Query

```sql
SELECT Department, COUNT(*) AS TotalEmployees, AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY Department;
```

## Result

| Department | TotalEmployees | AverageSalary |
|---|---:|---:|
| HR | 1 | 60000 |
| IT | 3 | 65000 |
| Sales | 2 | 55000 |

## Mermaid Diagram

```mermaid
flowchart TD
    A[Employees] --> B[GROUP BY Department]
    B --> C[Sales group]
    B --> D[IT group]
    B --> E[HR group]
    C --> F[COUNT 2, AVG 55000]
    D --> G[COUNT 3, AVG 65000]
    E --> H[COUNT 1, AVG 60000]
```

---

# 4. Explain All Types of Joins in SQL

A `JOIN` combines rows from two or more tables.

## Tables

### Employees

| EmployeeID | Name | DepartmentID |
|---:|---|---:|
| 1 | Anna | 1 |
| 2 | John | 1 |
| 3 | Mike | 2 |
| 4 | Sarah | 2 |
| 5 | Tom | 2 |
| 6 | Emma | 3 |
| 7 | David | NULL |

### Departments

| DepartmentID | DepartmentName |
|---:|---|
| 1 | Sales |
| 2 | IT |
| 3 | HR |
| 4 | Finance |

## INNER JOIN

Returns only rows that match in both tables.

```sql
SELECT e.Name, d.DepartmentName
FROM Employees e
INNER JOIN Departments d
ON e.DepartmentID = d.DepartmentID;
```

### Result

| Name | DepartmentName |
|---|---|
| Anna | Sales |
| John | Sales |
| Mike | IT |
| Sarah | IT |
| Tom | IT |
| Emma | HR |

## LEFT JOIN

Returns all rows from the left table and matching rows from the right table.

```sql
SELECT e.Name, d.DepartmentName
FROM Employees e
LEFT JOIN Departments d
ON e.DepartmentID = d.DepartmentID;
```

### Result

| Name | DepartmentName |
|---|---|
| Anna | Sales |
| John | Sales |
| Mike | IT |
| Sarah | IT |
| Tom | IT |
| Emma | HR |
| David | NULL |

## RIGHT JOIN

Returns all rows from the right table and matching rows from the left table.

```sql
SELECT e.Name, d.DepartmentName
FROM Employees e
RIGHT JOIN Departments d
ON e.DepartmentID = d.DepartmentID;
```

### Result

| Name | DepartmentName |
|---|---|
| Anna | Sales |
| John | Sales |
| Mike | IT |
| Sarah | IT |
| Tom | IT |
| Emma | HR |
| NULL | Finance |

## FULL OUTER JOIN

Returns all rows from both tables.

```sql
SELECT e.Name, d.DepartmentName
FROM Employees e
FULL OUTER JOIN Departments d
ON e.DepartmentID = d.DepartmentID;
```

### Result

| Name | DepartmentName |
|---|---|
| Anna | Sales |
| John | Sales |
| Mike | IT |
| Sarah | IT |
| Tom | IT |
| Emma | HR |
| David | NULL |
| NULL | Finance |

## CROSS JOIN

Returns every possible combination.

```sql
SELECT e.Name, d.DepartmentName
FROM Employees e
CROSS JOIN Departments d;
```

### Result Example

If there are 7 employees and 4 departments, the result has:

| Calculation | Total Rows |
|---|---:|
| 7 × 4 | 28 |

Example rows:

| Name | DepartmentName |
|---|---|
| Anna | Sales |
| Anna | IT |
| Anna | HR |
| Anna | Finance |
| John | Sales |

## SELF JOIN

A table joined with itself.

```sql
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employees e
LEFT JOIN Employees m
ON e.ManagerID = m.EmployeeID;
```

### Result

| Employee | Manager |
|---|---|
| Anna | NULL |
| John | Anna |
| Mike | Anna |
| Sarah | Mike |
| Tom | Mike |
| Emma | Anna |

```mermaid
flowchart TD
    A[SQL Joins] --> B[INNER JOIN]
    A --> C[LEFT JOIN]
    A --> D[RIGHT JOIN]
    A --> E[FULL OUTER JOIN]
    A --> F[CROSS JOIN]
    A --> G[SELF JOIN]
```

---

# 5. What Are Triggers in SQL?

A trigger is SQL code that runs automatically when an event happens in a table.

Common events are `INSERT`, `UPDATE`, and `DELETE`.

## Example Tables

### Employees before insert

| EmployeeID | Name | Salary |
|---:|---|---:|
| 1 | Anna | 50000 |

### AuditLog before insert

| LogID | Message |
|---:|---|
| | |

## Trigger

```sql
CREATE TRIGGER trg_AfterEmployeeInsert
ON Employees
AFTER INSERT
AS
BEGIN
    INSERT INTO AuditLog (Message)
    VALUES ('New employee was inserted');
END;
```

## Insert Query

```sql
INSERT INTO Employees (EmployeeID, Name, Salary)
VALUES (2, 'John', 60000);
```

## AuditLog Result After Insert

| LogID | Message |
|---:|---|
| 1 | New employee was inserted |

```mermaid
flowchart LR
    A[INSERT Employee] --> B[Trigger runs automatically]
    B --> C[AuditLog updated]
```

---

# 6. What Is Stored Procedure in SQL?

A stored procedure is a saved SQL block inside the database. It can be reused many times.

## Procedure

```sql
CREATE PROCEDURE GetEmployeesByDepartment
    @Department VARCHAR(50)
AS
BEGIN
    SELECT Name, Department, Salary
    FROM Employees
    WHERE Department = @Department;
END;
```

## Execute

```sql
EXEC GetEmployeesByDepartment @Department = 'IT';
```

## Result

| Name | Department | Salary |
|---|---|---:|
| Mike | IT | 70000 |
| Sarah | IT | 80000 |
| Tom | IT | 45000 |

```mermaid
flowchart TD
    A[User calls procedure] --> B[Procedure runs SQL query]
    B --> C[Result returned]
```

---

# 7. Explain Types of Window Functions

Window functions calculate values across related rows without collapsing rows like `GROUP BY`.

## Example Table

| Name | Department | Salary |
|---|---|---:|
| Anna | IT | 90000 |
| John | IT | 80000 |
| Mike | IT | 80000 |
| Sarah | Sales | 70000 |
| Tom | Sales | 60000 |

## ROW_NUMBER

Gives each row a unique number.

```sql
SELECT Name, Salary,
       ROW_NUMBER() OVER (ORDER BY Salary DESC) AS RowNumber
FROM Employees;
```

### Result

| Name | Salary | RowNumber |
|---|---:|---:|
| Anna | 90000 | 1 |
| John | 80000 | 2 |
| Mike | 80000 | 3 |
| Sarah | 70000 | 4 |
| Tom | 60000 | 5 |

## RANK

Gives the same rank for ties, but skips the next rank.

```sql
SELECT Name, Salary,
       RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
FROM Employees;
```

### Result

| Name | Salary | SalaryRank |
|---|---:|---:|
| Anna | 90000 | 1 |
| John | 80000 | 2 |
| Mike | 80000 | 2 |
| Sarah | 70000 | 4 |
| Tom | 60000 | 5 |

## DENSE_RANK

Gives the same rank for ties, but does not skip ranks.

```sql
SELECT Name, Salary,
       DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseRank
FROM Employees;
```

### Result

| Name | Salary | DenseRank |
|---|---:|---:|
| Anna | 90000 | 1 |
| John | 80000 | 2 |
| Mike | 80000 | 2 |
| Sarah | 70000 | 3 |
| Tom | 60000 | 4 |

## LEAD

Gets a value from the next row.

```sql
SELECT Name, Salary,
       LEAD(Salary) OVER (ORDER BY Salary DESC) AS NextSalary
FROM Employees;
```

### Result

| Name | Salary | NextSalary |
|---|---:|---:|
| Anna | 90000 | 80000 |
| John | 80000 | 80000 |
| Mike | 80000 | 70000 |
| Sarah | 70000 | 60000 |
| Tom | 60000 | NULL |

## LAG

Gets a value from the previous row.

```sql
SELECT Name, Salary,
       LAG(Salary) OVER (ORDER BY Salary DESC) AS PreviousSalary
FROM Employees;
```

### Result

| Name | Salary | PreviousSalary |
|---|---:|---:|
| Anna | 90000 | NULL |
| John | 80000 | 90000 |
| Mike | 80000 | 80000 |
| Sarah | 70000 | 80000 |
| Tom | 60000 | 70000 |

```mermaid
flowchart TD
    A[Window Functions] --> B[ROW_NUMBER]
    A --> C[RANK]
    A --> D[DENSE_RANK]
    A --> E[LEAD]
    A --> F[LAG]
```

---

# 8. What Is Difference Between DELETE and TRUNCATE?

`DELETE` removes selected rows.  
`TRUNCATE` removes all rows from a table.

## DELETE Example

### Employees before

| EmployeeID | Name | Department |
|---:|---|---|
| 1 | Anna | Sales |
| 2 | John | Sales |
| 3 | Mike | IT |

```sql
DELETE FROM Employees
WHERE Department = 'Sales';
```

### Employees after DELETE

| EmployeeID | Name | Department |
|---:|---|---|
| 3 | Mike | IT |

## TRUNCATE Example

```sql
TRUNCATE TABLE Employees;
```

### Employees after TRUNCATE

| EmployeeID | Name | Department |
|---:|---|---|
| | | |

## Difference Table

| DELETE | TRUNCATE |
|---|---|
| Removes selected rows | Removes all rows |
| Can use `WHERE` | Cannot use `WHERE` |
| Slower for large tables | Faster for large tables |
| DML command | DDL command |

---

# 9. What Is Difference Between DML, DDL and DCL?

## DML

DML means Data Manipulation Language. It changes data inside tables.

```sql
INSERT INTO Employees (EmployeeID, Name, Department)
VALUES (7, 'David', 'Finance');
```

### Result

| EmployeeID | Name | Department |
|---:|---|---|
| 7 | David | Finance |

## DDL

DDL means Data Definition Language. It changes the structure of the database.

```sql
CREATE TABLE Projects (
    ProjectID INT,
    ProjectName VARCHAR(100)
);
```

### Result

| Table Created | Columns |
|---|---|
| Projects | ProjectID, ProjectName |

## DCL

DCL means Data Control Language. It controls permissions.

```sql
GRANT SELECT ON Employees TO user1;
```

### Result

| User | Permission | Table |
|---|---|---|
| user1 | SELECT | Employees |

## Summary

| Type | Meaning | Examples |
|---|---|---|
| DML | Changes data | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| DDL | Changes structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DCL | Controls access | `GRANT`, `REVOKE` |

---

# 10. What Are Aggregate Functions and When Do We Use Them?

Aggregate functions calculate one value from many rows.

Common aggregate functions:

| Function | Meaning |
|---|---|
| `COUNT()` | Counts rows |
| `SUM()` | Adds values |
| `AVG()` | Calculates average |
| `MIN()` | Finds smallest value |
| `MAX()` | Finds largest value |

## Query

```sql
SELECT
    COUNT(*) AS TotalEmployees,
    SUM(Salary) AS TotalSalary,
    AVG(Salary) AS AverageSalary,
    MIN(Salary) AS LowestSalary,
    MAX(Salary) AS HighestSalary
FROM Employees;
```

## Result

| TotalEmployees | TotalSalary | AverageSalary | LowestSalary | HighestSalary |
|---:|---:|---:|---:|---:|
| 6 | 365000 | 60833.33 | 45000 | 80000 |

---

# 11. Which Is Faster Between CTE and Subquery?

There is no fixed answer. A CTE is not always faster than a subquery, and a subquery is not always faster than a CTE.

The database optimizer often converts both into a similar execution plan.

## CTE Example

```sql
WITH HighSalaryEmployees AS (
    SELECT Name, Salary
    FROM Employees
    WHERE Salary > 60000
)
SELECT *
FROM HighSalaryEmployees;
```

## Result

| Name | Salary |
|---|---:|
| Mike | 70000 |
| Sarah | 80000 |

## Subquery Example

```sql
SELECT *
FROM (
    SELECT Name, Salary
    FROM Employees
    WHERE Salary > 60000
) AS HighSalaryEmployees;
```

## Result

| Name | Salary |
|---|---:|
| Mike | 70000 |
| Sarah | 80000 |

## Conclusion

| CTE | Subquery |
|---|---|
| Better readability | Good for small nested logic |
| Useful for recursive queries | Useful inside `WHERE` or `FROM` |
| Not always faster | Not always faster |

---

# 12. What Are Constraints and Types of Constraints?

Constraints are rules applied to table columns to control what data can be stored.

## Example

```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Email VARCHAR(100) UNIQUE,
    Age INT CHECK (Age >= 18),
    Name VARCHAR(100) NOT NULL
);
```

## Result Structure

| Column | Constraint | Meaning |
|---|---|---|
| StudentID | PRIMARY KEY | Must be unique and not null |
| Email | UNIQUE | No duplicate emails |
| Age | CHECK | Age must be 18 or above |
| Name | NOT NULL | Name is required |

## Main Types

| Constraint | Use |
|---|---|
| `PRIMARY KEY` | Uniquely identifies each row |
| `FOREIGN KEY` | Links two tables |
| `UNIQUE` | Prevents duplicate values |
| `NOT NULL` | Prevents empty values |
| `CHECK` | Validates values |
| `DEFAULT` | Gives a default value |

---

# 13. Types of Keys

Keys are used to identify rows and create relationships between tables.

## Example Tables

### Students

| StudentID | Email | ClassID |
|---:|---|---:|
| 1 | anna@mail.com | 10 |
| 2 | john@mail.com | 10 |

### Classes

| ClassID | ClassName |
|---:|---|
| 10 | SQL Basics |

## Types of Keys

| Key Type | Meaning | Example |
|---|---|---|
| Primary Key | Unique row identifier | `StudentID` |
| Foreign Key | Links to another table | `ClassID` |
| Candidate Key | Could become primary key | `Email` |
| Alternate Key | Candidate key not chosen as primary | `Email` |
| Composite Key | Key made of multiple columns | `StudentID + CourseID` |
| Super Key | Any column set that uniquely identifies a row | `StudentID + Email` |

## Result Relationship

| Student | ClassName |
|---|---|
| Anna | SQL Basics |
| John | SQL Basics |

---

# 14. Different Types of Operators

SQL operators are symbols or words used to perform operations in queries.

## Arithmetic Operators

```sql
SELECT Name, Salary, Salary + 5000 AS NewSalary
FROM Employees;
```

### Result Example

| Name | Salary | NewSalary |
|---|---:|---:|
| Anna | 50000 | 55000 |
| John | 60000 | 65000 |

## Comparison Operators

```sql
SELECT Name, Salary
FROM Employees
WHERE Salary >= 70000;
```

### Result

| Name | Salary |
|---|---:|
| Mike | 70000 |
| Sarah | 80000 |

## Logical Operators

```sql
SELECT Name, Department, Salary
FROM Employees
WHERE Department = 'IT' AND Salary > 60000;
```

### Result

| Name | Department | Salary |
|---|---|---:|
| Mike | IT | 70000 |
| Sarah | IT | 80000 |

## Common Operator Types

| Type | Examples |
|---|---|
| Arithmetic | `+`, `-`, `*`, `/` |
| Comparison | `=`, `<>`, `>`, `<`, `>=`, `<=` |
| Logical | `AND`, `OR`, `NOT` |
| Pattern | `LIKE` |
| Range | `BETWEEN` |
| List | `IN` |
| Null check | `IS NULL`, `IS NOT NULL` |

---

# 15. Difference Between GROUP BY and WHERE

`WHERE` filters rows.  
`GROUP BY` groups rows.

## WHERE Query

```sql
SELECT Name, Department, Salary
FROM Employees
WHERE Department = 'IT';
```

## Result

| Name | Department | Salary |
|---|---|---:|
| Mike | IT | 70000 |
| Sarah | IT | 80000 |
| Tom | IT | 45000 |

## GROUP BY Query

```sql
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY Department;
```

## Result

| Department | TotalEmployees |
|---|---:|
| HR | 1 |
| IT | 3 |
| Sales | 2 |

---

# 16. What Are Views?

A view is a virtual table based on a SQL query. It does not usually store data itself; it shows data from one or more tables.

## Create View

```sql
CREATE VIEW ITEmployees AS
SELECT Name, Department, Salary
FROM Employees
WHERE Department = 'IT';
```

## Use View

```sql
SELECT *
FROM ITEmployees;
```

## Result

| Name | Department | Salary |
|---|---|---:|
| Mike | IT | 70000 |
| Sarah | IT | 80000 |
| Tom | IT | 45000 |

```mermaid
flowchart LR
    A[Employees table] --> B[View: ITEmployees]
    B --> C[User selects from view]
```

---

# 17. What Are Different Types of Constraints?

This is similar to question 12.

## Constraint Examples

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Amount DECIMAL(10,2) CHECK (Amount > 0),
    Status VARCHAR(20) DEFAULT 'Pending'
);
```

## Result Structure

| Column | Constraint | Example Valid Value |
|---|---|---|
| OrderID | PRIMARY KEY | 1 |
| CustomerID | NOT NULL | 100 |
| Email | UNIQUE | user@mail.com |
| Amount | CHECK | 250.00 |
| Status | DEFAULT | Pending |

---

# 18. What Is Difference Between VARCHAR and NVARCHAR?

`VARCHAR` stores non-Unicode text.  
`NVARCHAR` stores Unicode text.

Unicode supports more languages and special characters.

## Example

```sql
CREATE TABLE Users (
    NameEnglish VARCHAR(50),
    NameUnicode NVARCHAR(50)
);
```

```sql
INSERT INTO Users (NameEnglish, NameUnicode)
VALUES ('Anna', N'Åse');
```

## Result

| NameEnglish | NameUnicode |
|---|---|
| Anna | Åse |

## Difference

| VARCHAR | NVARCHAR |
|---|---|
| Uses less storage for basic English text | Uses more storage |
| Good for simple ASCII text | Good for international characters |
| Example: `Anna` | Example: `Åse`, `李`, `محمد` |

---

# 19. Similar for CHAR and NCHAR

`CHAR` stores fixed-length non-Unicode text.  
`NCHAR` stores fixed-length Unicode text.

## Example

```sql
CREATE TABLE Codes (
    Code1 CHAR(5),
    Code2 NCHAR(5)
);
```

```sql
INSERT INTO Codes (Code1, Code2)
VALUES ('A1', N'Å1');
```

## Result

| Code1 | Stored as | Code2 | Stored as |
|---|---|---|---|
| A1 | `A1   ` | Å1 | `Å1   ` |

`CHAR(5)` and `NCHAR(5)` always reserve space for 5 characters.

---

# 20. What Are Indexes and Their Types?

An index helps the database find rows faster. It works like an index in a book.

## Query Without Index

```sql
SELECT *
FROM Employees
WHERE EmployeeID = 4;
```

Without an index, the database may scan many rows.

## Create Index

```sql
CREATE INDEX idx_employee_id
ON Employees(EmployeeID);
```

## Query Result

| EmployeeID | Name | Department | Salary |
|---:|---|---|---:|
| 4 | Sarah | IT | 80000 |

## Types of Indexes

| Index Type | Meaning |
|---|---|
| Clustered Index | Sorts and stores the actual table data |
| Non-Clustered Index | Separate structure pointing to table rows |
| Unique Index | Prevents duplicate values |
| Composite Index | Index on multiple columns |
| Full-Text Index | Helps search text |

---

# 21. What Is an Index? Explain Its Different Types

An index improves search speed, but it can slow down inserts, updates, and deletes because the index must also be updated.

## Example

```sql
CREATE INDEX idx_department_salary
ON Employees(Department, Salary);
```

## Query Using Index

```sql
SELECT Name, Salary
FROM Employees
WHERE Department = 'IT'
ORDER BY Salary DESC;
```

## Result

| Name | Salary |
|---|---:|
| Sarah | 80000 |
| Mike | 70000 |
| Tom | 45000 |

## Index Type Result Explanation

| Type | Good For |
|---|---|
| Clustered | Fast range searches on sorted data |
| Non-clustered | Fast lookup on specific columns |
| Composite | Searching by multiple columns |
| Unique | Enforcing uniqueness |

---

# 22. List the Different Types of Relationships in SQL

Relationships describe how tables connect.

## Types

| Relationship | Meaning | Example |
|---|---|---|
| One-to-One | One row relates to one row | One person has one passport |
| One-to-Many | One row relates to many rows | One department has many employees |
| Many-to-Many | Many rows relate to many rows | Students and courses |

## One-to-Many Example

```sql
SELECT d.DepartmentName, e.Name
FROM Departments d
JOIN Employees e
ON d.DepartmentID = e.DepartmentID;
```

## Result

| DepartmentName | Name |
|---|---|
| Sales | Anna |
| Sales | John |
| IT | Mike |
| IT | Sarah |
| IT | Tom |
| HR | Emma |

```mermaid
erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : has
```

---

# 23. Differentiate Between UNION and UNION ALL

`UNION` combines result sets and removes duplicates.  
`UNION ALL` combines result sets and keeps duplicates.

## Table A Result

| Name |
|---|
| Anna |
| John |

## Table B Result

| Name |
|---|
| John |
| Mike |

## UNION Query

```sql
SELECT Name FROM TableA
UNION
SELECT Name FROM TableB;
```

## UNION Result

| Name |
|---|
| Anna |
| John |
| Mike |

## UNION ALL Query

```sql
SELECT Name FROM TableA
UNION ALL
SELECT Name FROM TableB;
```

## UNION ALL Result

| Name |
|---|
| Anna |
| John |
| John |
| Mike |

---

# 24. How Many Types of Clauses in SQL?

SQL clauses are parts of a SQL statement.

## Common Clauses

| Clause | Use |
|---|---|
| `SELECT` | Chooses columns |
| `FROM` | Chooses table |
| `WHERE` | Filters rows |
| `GROUP BY` | Groups rows |
| `HAVING` | Filters groups |
| `ORDER BY` | Sorts result |
| `LIMIT` / `TOP` | Limits result rows |

## Query

```sql
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employees
WHERE Salary > 50000
GROUP BY Department
HAVING COUNT(*) >= 1
ORDER BY TotalEmployees DESC;
```

## Result

| Department | TotalEmployees |
|---|---:|
| IT | 2 |
| HR | 1 |
| Sales | 1 |

---

# 25. What Is the Difference Between UNION and UNION ALL in SQL?

This is the same as question 23.

## Difference

| UNION | UNION ALL |
|---|---|
| Removes duplicate rows | Keeps duplicate rows |
| Usually slower | Usually faster |
| Good when unique results are needed | Good when all results are needed |

## Example Result

| Query | Result Names |
|---|---|
| `UNION` | Anna, John, Mike |
| `UNION ALL` | Anna, John, John, Mike |

---

# 26. What Are the Various Types of Relationships in SQL?

This is the same as question 22.

## Example Relationship Results

### One-to-One

| Person | Passport |
|---|---|
| Anna | P100 |

### One-to-Many

| Department | Employee |
|---|---|
| IT | Mike |
| IT | Sarah |
| IT | Tom |

### Many-to-Many

| Student | Course |
|---|---|
| Anna | SQL |
| Anna | Python |
| John | SQL |

```mermaid
erDiagram
    STUDENTS }o--o{ COURSES : enrolls_in
```

---

# 27. Difference Between Primary Key and Secondary Key

A primary key uniquely identifies each row in a table.

A secondary key is usually a non-unique column used for searching or indexing.

## Example Table

| EmployeeID | Name | Department |
|---:|---|---|
| 1 | Anna | Sales |
| 2 | John | Sales |
| 3 | Mike | IT |

## Difference

| Primary Key | Secondary Key |
|---|---|
| Must be unique | Can have duplicate values |
| Cannot be NULL | Can often be NULL |
| Identifies each row | Helps search/filter data |
| Example: `EmployeeID` | Example: `Department` |

## Query Using Secondary Key

```sql
SELECT *
FROM Employees
WHERE Department = 'Sales';
```

## Result

| EmployeeID | Name | Department |
|---:|---|---|
| 1 | Anna | Sales |
| 2 | John | Sales |

---

# 28. What Is the Difference Between WHERE and HAVING?

This is a repeated question. See question 2.

## Short Answer

| WHERE | HAVING |
|---|---|
| Filters rows | Filters groups |
| Used before grouping | Used after grouping |

## Example Result

| Query Type | Example Output |
|---|---|
| `WHERE Salary > 60000` | Mike and Sarah |
| `HAVING COUNT(*) > 1` | IT and Sales departments |

---

# 29. Find the Second Highest Salary of an Employee

## Query Using DENSE_RANK

```sql
SELECT Name, Salary
FROM (
    SELECT Name, Salary,
           DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM Employees
) x
WHERE SalaryRank = 2;
```

## Result

Using this salary list:

| Name | Salary |
|---|---:|
| Sarah | 80000 |
| Mike | 70000 |
| John | 60000 |
| Emma | 60000 |
| Anna | 50000 |
| Tom | 45000 |

The second highest salary is:

| Name | Salary |
|---|---:|
| Mike | 70000 |

## Alternative Query

```sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM Employees
WHERE Salary < (
    SELECT MAX(Salary)
    FROM Employees
);
```

## Result

| SecondHighestSalary |
|---:|
| 70000 |

---

# 30. Write Retention Query in SQL

Retention means checking how many users return after their first activity.

## Example Table: UserActivity

| UserID | ActivityDate |
|---:|---|
| 1 | 2024-01-01 |
| 1 | 2024-01-02 |
| 2 | 2024-01-01 |
| 3 | 2024-01-01 |
| 3 | 2024-01-03 |

## Query: Day 1 Retention

```sql
WITH first_activity AS (
    SELECT UserID, MIN(ActivityDate) AS FirstDate
    FROM UserActivity
    GROUP BY UserID
)
SELECT
    f.FirstDate,
    COUNT(DISTINCT f.UserID) AS TotalUsers,
    COUNT(DISTINCT a.UserID) AS RetainedUsers
FROM first_activity f
LEFT JOIN UserActivity a
ON f.UserID = a.UserID
AND a.ActivityDate = DATEADD(day, 1, f.FirstDate)
GROUP BY f.FirstDate;
```

## Result

| FirstDate | TotalUsers | RetainedUsers |
|---|---:|---:|
| 2024-01-01 | 3 | 1 |

User 1 returned the next day, so retained users = 1.

---

# 31. Write Year-on-Year Growth in SQL

Year-on-year growth compares one year with the previous year.

## Example Table: Sales

| Year | Revenue |
|---:|---:|
| 2021 | 100000 |
| 2022 | 130000 |
| 2023 | 156000 |

## Query

```sql
SELECT
    Year,
    Revenue,
    LAG(Revenue) OVER (ORDER BY Year) AS PreviousYearRevenue,
    ((Revenue - LAG(Revenue) OVER (ORDER BY Year)) * 100.0 /
        LAG(Revenue) OVER (ORDER BY Year)) AS YoYGrowthPercent
FROM Sales;
```

## Result

| Year | Revenue | PreviousYearRevenue | YoYGrowthPercent |
|---:|---:|---:|---:|
| 2021 | 100000 | NULL | NULL |
| 2022 | 130000 | 100000 | 30.00 |
| 2023 | 156000 | 130000 | 20.00 |

---

# 32. Write a Query for Cumulative Sum in SQL

A cumulative sum is a running total.

## Example Table: DailySales

| SaleDate | Amount |
|---|---:|
| 2024-01-01 | 100 |
| 2024-01-02 | 150 |
| 2024-01-03 | 200 |

## Query

```sql
SELECT
    SaleDate,
    Amount,
    SUM(Amount) OVER (ORDER BY SaleDate) AS CumulativeAmount
FROM DailySales;
```

## Result

| SaleDate | Amount | CumulativeAmount |
|---|---:|---:|
| 2024-01-01 | 100 | 100 |
| 2024-01-02 | 150 | 250 |
| 2024-01-03 | 200 | 450 |

---

# 33. Difference Between Function and Stored Procedure

A function returns a value.  
A stored procedure performs an action and may or may not return data.

## Function Example

```sql
CREATE FUNCTION GetAnnualSalary(@Salary INT)
RETURNS INT
AS
BEGIN
    RETURN @Salary * 12;
END;
```

## Use Function

```sql
SELECT Name, dbo.GetAnnualSalary(Salary) AS AnnualSalary
FROM Employees
WHERE Name = 'Anna';
```

## Function Result

| Name | AnnualSalary |
|---|---:|
| Anna | 600000 |

## Stored Procedure Example

```sql
CREATE PROCEDURE GetEmployeeByName
    @Name VARCHAR(50)
AS
BEGIN
    SELECT Name, Department, Salary
    FROM Employees
    WHERE Name = @Name;
END;
```

## Execute Procedure

```sql
EXEC GetEmployeeByName @Name = 'Anna';
```

## Procedure Result

| Name | Department | Salary |
|---|---|---:|
| Anna | Sales | 50000 |

## Difference

| Function | Stored Procedure |
|---|---|
| Must return a value | May or may not return a value |
| Can be used inside `SELECT` | Usually executed with `EXEC` |
| Mainly for calculations | Mainly for tasks/actions |

---

# 34. Do We Use Variables in Views?

Normally, views do not accept variables or parameters.

A view is a saved query, not a function or stored procedure.

## View Example

```sql
CREATE VIEW HighSalaryEmployees AS
SELECT Name, Department, Salary
FROM Employees
WHERE Salary > 60000;
```

## Query View

```sql
SELECT *
FROM HighSalaryEmployees;
```

## Result

| Name | Department | Salary |
|---|---|---:|
| Mike | IT | 70000 |
| Sarah | IT | 80000 |

## If You Need Variables

Use a stored procedure instead.

```sql
CREATE PROCEDURE GetEmployeesAboveSalary
    @MinSalary INT
AS
BEGIN
    SELECT Name, Department, Salary
    FROM Employees
    WHERE Salary > @MinSalary;
END;
```

## Procedure Result for `@MinSalary = 60000`

| Name | Department | Salary |
|---|---|---:|
| Mike | IT | 70000 |
| Sarah | IT | 80000 |

---

# 35. What Are the Limitations of Views?

Views are useful, but they have limitations.

## Example View

```sql
CREATE VIEW DepartmentSalarySummary AS
SELECT Department, AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY Department;
```

## View Result

| Department | AverageSalary |
|---|---:|
| HR | 60000 |
| IT | 65000 |
| Sales | 55000 |

## Limitations

| Limitation | Explanation |
|---|---|
| Cannot always update data | Complex views with joins or grouping may not be updateable |
| May be slower | A view can run the underlying query each time |
| No parameters | Views normally cannot accept variables |
| Depends on base tables | If base table changes, the view may break |
| Cannot always use `ORDER BY` | `ORDER BY` is limited inside views |

## Example of a View That Is Hard to Update

```sql
CREATE VIEW DepartmentCount AS
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY Department;
```

## Result

| Department | TotalEmployees |
|---|---:|
| HR | 1 |
| IT | 3 |
| Sales | 2 |

This view is based on grouped data, so updating it directly is usually not allowed.

---

# Final Summary

| Topic | Main Idea |
|---|---|
| `WHERE` | Filters rows |
| `GROUP BY` | Groups rows |
| `HAVING` | Filters groups |
| `JOIN` | Combines tables |
| Trigger | Runs automatically |
| Stored Procedure | Saved reusable SQL code |
| Window Function | Calculates across related rows |
| Index | Speeds up search |
| View | Virtual table |
| Constraint | Rule for table data |

