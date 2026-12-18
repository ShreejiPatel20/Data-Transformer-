# Data Transformer – MySQL SQL Practice Project

A collection of MySQL queries that demonstrate common **data transformation** techniques: joins, subqueries, date/time functions, string functions, window functions and conditional logic (`CASE`). All queries run on a small sample database called `data_transformer`.

- **Database:** MySQL Community Server (GPL)
- **Script:** `data_transformer.sql`
- **Schema:** `data_transformer`

---

## Table of Contents

1. [Database Schema](#database-schema)
2. [Sample Data](#sample-data)
3. [Queries](#queries)
   - [Joins](#1-joins)
   - [Subqueries](#2-subqueries)
   - [Date Functions](#3-date-functions)
   - [String Functions](#4-string-functions)
   - [Window Functions](#5-window-functions)
   - [CASE Expressions](#6-case-expressions)
4. [How to Run](#how-to-run)
5. [Concepts Covered](#concepts-covered)

---

## Database Schema

```sql
CREATE DATABASE data_transformer;
USE data_transformer;

CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Email VARCHAR(100),
    RegistrationDate DATE
);

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount DECIMAL(10, 2),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Department VARCHAR(50),
    HireDate DATE,
    Salary DECIMAL(10, 2)
);
```

**Relationship:** `Orders.CustomerID` → `Customers.CustomerID` (one customer can have many orders). `Employees` is a standalone table.

---

## Sample Data

```sql
INSERT INTO Customers (CustomerID, FirstName, LastName, Email, RegistrationDate) VALUES
(1, 'John', 'Doe', 'john.doe@email.com', '2022-03-15'),
(2, 'Jane', 'Smith', 'jane.smith@email.com', '2021-11-02');

INSERT INTO Orders (OrderID, CustomerID, OrderDate, TotalAmount) VALUES
(101, 1, '2023-07-01', 150.50),
(102, 2, '2023-07-03', 200.75);

INSERT INTO Employees (EmployeeID, FirstName, LastName, Department, HireDate, Salary) VALUES
(1, 'Mark', 'Johnson', 'Sales', '2020-01-15', 50000.00),
(2, 'Susan', 'Lee', 'HR', '2021-03-20', 55000.00);
```

---

## Queries

### 1. Joins

**INNER JOIN** – orders together with their customer details

```sql
SELECT o.OrderID, o.OrderDate, o.TotalAmount,
       c.CustomerID, c.FirstName, c.LastName, c.Email, c.RegistrationDate
FROM Orders o
INNER JOIN Customers c ON o.CustomerID = c.CustomerID;
```

| OrderID | OrderDate  | TotalAmount | CustomerID | FirstName | LastName | Email                | RegistrationDate |
|---------|------------|-------------|------------|-----------|----------|----------------------|------------------|
| 101     | 07/01/2023 | 150.50      | 1          | John      | Doe      | john.doe@email.com   | 03/15/2022       |
| 102     | 07/03/2023 | 200.75      | 2          | Jane      | Smith    | jane.smith@email.com | 11/02/2021       |

**LEFT JOIN** – all customers, with their orders if any

```sql
SELECT c.CustomerID, c.FirstName, c.LastName, c.Email, c.RegistrationDate,
       o.OrderID, o.OrderDate, o.TotalAmount
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID;
```

**RIGHT JOIN** – all orders, with customer details if any

```sql
SELECT o.OrderID, o.OrderDate, o.TotalAmount,
       c.CustomerID, c.FirstName, c.LastName, c.Email, c.RegistrationDate
FROM Customers c
RIGHT JOIN Orders o ON c.CustomerID = o.CustomerID;
```

**FULL OUTER JOIN (emulated)** – MySQL has no `FULL OUTER JOIN`, so a `LEFT JOIN` and `RIGHT JOIN` are combined with `UNION`

```sql
SELECT c.CustomerID, c.FirstName, c.LastName, c.Email, c.RegistrationDate,
       o.OrderID, o.OrderDate, o.TotalAmount
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
UNION
SELECT c.CustomerID, c.FirstName, c.LastName, c.Email, c.RegistrationDate,
       o.OrderID, o.OrderDate, o.TotalAmount
FROM Customers c
RIGHT JOIN Orders o ON c.CustomerID = o.CustomerID;
```

| CustomerID | FirstName | LastName | Email                | RegistrationDate | OrderID | OrderDate  | TotalAmount |
|------------|-----------|----------|----------------------|------------------|---------|------------|-------------|
| 1          | John      | Doe      | john.doe@email.com   | 03/15/2022       | 101     | 07/01/2023 | 150.50      |
| 2          | Jane      | Smith    | jane.smith@email.com | 11/02/2021       | 102     | 07/03/2023 | 200.75      |

---

### 2. Subqueries

**Customers with an order above the average order amount**

```sql
SELECT DISTINCT c.CustomerID, c.FirstName, c.LastName, c.Email
FROM Customers c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.TotalAmount > (SELECT AVG(TotalAmount) FROM Orders);
```

| CustomerID | FirstName | LastName | Email                |
|------------|-----------|----------|----------------------|
| 2          | Jane      | Smith    | jane.smith@email.com |

**Employees earning more than the average salary**

```sql
SELECT EmployeeID, FirstName, LastName, Department, HireDate, Salary
FROM Employees
WHERE Salary > (SELECT AVG(Salary) FROM Employees);
```

| EmployeeID | FirstName | LastName | Department | HireDate   | Salary   |
|------------|-----------|----------|------------|------------|----------|
| 2          | Susan     | Lee      | HR         | 03/20/2021 | 55000.00 |

---

### 3. Date Functions

**Extract year and month** – `YEAR()`, `MONTH()`

```sql
SELECT OrderID, OrderDate, YEAR(OrderDate) AS OrderYear, MONTH(OrderDate) AS OrderMonth
FROM Orders;
```

| OrderID | OrderDate  | OrderYear | OrderMonth |
|---------|------------|-----------|------------|
| 101     | 07/01/2023 | 2023      | 7          |
| 102     | 07/03/2023 | 2023      | 7          |

**Days since order** – `DATEDIFF()`, `CURDATE()`

```sql
SELECT OrderID, OrderDate, DATEDIFF(CURDATE(), OrderDate) AS DaysSinceOrder
FROM Orders;
```

> The result depends on the day the query is run (shown output: 1266 and 1264 days).

**Format a date** – `DATE_FORMAT()`

```sql
SELECT OrderID, OrderDate, DATE_FORMAT(OrderDate, '%d-%b-%Y') AS FormattedOrderDate
FROM Orders;
```

| OrderID | OrderDate  | FormattedOrderDate |
|---------|------------|--------------------|
| 101     | 07/01/2023 | 01-Jul-2023        |
| 102     | 07/03/2023 | 03-Jul-2023        |

---

### 4. String Functions

**Concatenate** – `CONCAT()`

```sql
SELECT CustomerID, CONCAT(FirstName, ' ', LastName) AS FullName
FROM Customers;
```

| CustomerID | FullName   |
|------------|------------|
| 1          | John Doe   |
| 2          | Jane Smith |

**Replace text** – `REPLACE()`

```sql
SELECT CustomerID, FirstName, REPLACE(FirstName, 'John', 'Jonathan') AS UpdatedFirstName
FROM Customers;
```

| CustomerID | FirstName | UpdatedFirstName |
|------------|-----------|------------------|
| 1          | John      | Jonathan         |
| 2          | Jane      | Jane             |

**Change case** – `UPPER()`, `LOWER()`

```sql
SELECT CustomerID, UPPER(FirstName) AS UpperFirstName, LOWER(LastName) AS LowerLastName
FROM Customers;
```

| CustomerID | UpperFirstName | LowerLastName |
|------------|----------------|---------------|
| 1          | JOHN           | doe           |
| 2          | JANE           | smith         |

**Remove extra spaces** – `TRIM()`

```sql
SELECT CustomerID, Email, TRIM(Email) AS TrimmedEmail
FROM Customers;
```

---

### 5. Window Functions

**Running total** – `SUM() OVER`

```sql
SELECT OrderID, CustomerID, OrderDate, TotalAmount,
       SUM(TotalAmount) OVER (ORDER BY OrderDate, OrderID) AS RunningTotal
FROM Orders;
```

| OrderID | CustomerID | OrderDate  | TotalAmount | RunningTotal |
|---------|------------|------------|-------------|--------------|
| 101     | 1          | 07/01/2023 | 150.50      | 150.50       |
| 102     | 2          | 07/03/2023 | 200.75      | 351.25       |

**Ranking** – `RANK() OVER`

```sql
SELECT OrderID, CustomerID, OrderDate, TotalAmount,
       RANK() OVER (ORDER BY TotalAmount DESC) AS OrderRank
FROM Orders;
```

| OrderID | CustomerID | OrderDate  | TotalAmount | OrderRank |
|---------|------------|------------|-------------|-----------|
| 102     | 2          | 07/03/2023 | 200.75      | 1         |
| 101     | 1          | 07/01/2023 | 150.50      | 2         |

---

### 6. CASE Expressions

**Discount rules on orders**

```sql
SELECT OrderID, CustomerID, OrderDate, TotalAmount,
       CASE
           WHEN TotalAmount > 1000 THEN TotalAmount * 0.10
           WHEN TotalAmount > 500  THEN TotalAmount * 0.05
           ELSE 0.00
       END AS DiscountAmount,
       CASE
           WHEN TotalAmount > 1000 THEN '10% off'
           WHEN TotalAmount > 500  THEN '5% off'
           ELSE 'No Discount'
       END AS DiscountCategory
FROM Orders;
```

| OrderID | CustomerID | OrderDate  | TotalAmount | DiscountAmount | DiscountCategory |
|---------|------------|------------|-------------|----------------|------------------|
| 101     | 1          | 07/01/2023 | 150.50      | 0.00           | No Discount      |
| 102     | 2          | 07/03/2023 | 200.75      | 0.00           | No Discount      |

**Salary categories for employees**

```sql
SELECT EmployeeID, FirstName, LastName, Department, Salary,
       CASE
           WHEN Salary >= 60000 THEN 'High'
           WHEN Salary >= 52000 THEN 'Medium'
           ELSE 'Low'
       END AS SalaryCategory
FROM Employees;
```

| EmployeeID | FirstName | LastName | Department | Salary   | SalaryCategory |
|------------|-----------|----------|------------|----------|----------------|
| 1          | Mark      | Johnson  | Sales      | 50000.00 | Low            |
| 2          | Susan     | Lee      | HR         | 55000.00 | Medium         |

---

## How to Run

1. Install **MySQL Server** (8.0 or newer recommended) and a client such as MySQL Workbench, DBeaver or the `mysql` CLI.
2. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
3. Run the script:
   ```bash
   mysql -u root -p < data_transformer.sql
   ```
   Or open `data_transformer.sql` in your SQL client and execute it.
4. Select the database and explore:
   ```sql
   USE data_transformer;
   SHOW TABLES;
   ```

---

## Concepts Covered

| Topic            | Features used                                              |
|------------------|------------------------------------------------------------|
| Table design     | `PRIMARY KEY`, `FOREIGN KEY`, `DECIMAL`, `VARCHAR`, `DATE` |
| Joins            | `INNER`, `LEFT`, `RIGHT`, emulated `FULL OUTER` via `UNION`|
| Subqueries       | Scalar subquery with `AVG()`                               |
| Date functions   | `YEAR`, `MONTH`, `DATEDIFF`, `CURDATE`, `DATE_FORMAT`      |
| String functions | `CONCAT`, `REPLACE`, `UPPER`, `LOWER`, `TRIM`              |
| Window functions | `SUM() OVER`, `RANK() OVER`                                |
| Conditional logic| `CASE WHEN ... THEN ... ELSE ... END`                      |

---

## Author

**Shreeji Patel** – B.Tech (AI & ML), GLS University

## License

This project is open source and available under the [MIT License](LICENSE).
