# Employee Management System: MySQL Practical Project

![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-4479A1?logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-336791)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A hands-on MySQL project that models employees and departments, enforces data integrity with constraints, combines related data with joins, and summarizes data with built-in functions.

---

## Technology Stack

| Technology | Role in this project |
|---|---|
| MySQL 8.0 or later | Relational database engine |
| SQL (DDL, DML, DQL) | Schema definition, data insertion, and querying |
| SQL notebooks (`.sqlnb`) | Running and documenting queries step by step |
| Built-in MySQL functions | String, numeric, date, and aggregate processing |

---

## Overview

The project is organized as three notebooks. Each one covers a single MySQL topic and works with the same employee dataset.

| Notebook | Topic | Database used |
|---|---|---|
| `SQL_Constrains.sqlnb` | Table constraints and data integrity | `employee_management_advanced` |
| `Join.sqlnb` | Combining data from multiple tables | `employee_management_joins` |
| `Built_in_functions.sqlnb` | Data analysis with built-in functions | `employee_management_advanced` |

---

## Project Structure

```
.
├── SQL_Constrains.sqlnb        # Constraints: creation, testing, modification
├── Join.sqlnb                  # Joins: INNER, LEFT, RIGHT, CROSS, and simulated FULL
├── Built_in_functions.sqlnb    # String, numeric, date, and aggregate functions
├── docs/
│   └── screenshots/            # Query output images used in this README
└── README.md
```

---

## Database Design

### Database: `employee_management_advanced`

**departments**

| Column | Data type | Constraints |
|---|---|---|
| `department_id` | INT | Primary key, auto-increment |
| `department_name` | VARCHAR(50) | Not null, unique |

**employees**

| Column | Data type | Constraints |
|---|---|---|
| `id` | INT | Primary key, auto-increment |
| `name` | VARCHAR(50) | Not null |
| `department_id` | INT | Not null, foreign key referencing `departments(department_id)` |
| `salary` | DECIMAL(10, 2) | Not null, check (`salary > 0`) |
| `join_date` | DATE | Not null, default `CURRENT_DATE` |
| `email` | VARCHAR(100) | Added with `ALTER TABLE`; the unique constraint is later dropped |

### Database: `employee_management_joins`

The same two tables are used, with a simpler definition. `department_id` is nullable, so an employee can exist without a department. This makes the differences between the join types visible in the results.

---

## Prerequisites

- MySQL 8.0.13 or later. Version 8.0.13 is required for expression defaults such as `DEFAULT (CURRENT_DATE)`. CHECK constraints are enforced from version 8.0.16.
- A SQL client or notebook environment that can open `.sqlnb` files and connect to a MySQL server.
- Basic knowledge of SQL.

---

## Getting Started

1. Clone the repository.

   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. Open the notebooks in your SQL client and connect to your MySQL server.

3. Run the notebooks in this order:

   1. `SQL_Constrains.sqlnb`: creates the `employee_management_advanced` database and its tables.
   2. `Built_in_functions.sqlnb`: depends on the database created in step 1.
   3. `Join.sqlnb`: independent. It creates its own database, `employee_management_joins`.

> **Note:** `SQL_Constrains.sqlnb` runs `CREATE DATABASE employee_management_advanced`. If the database already exists, drop it first with `DROP DATABASE employee_management_advanced;` before running the notebook again.

---

## Notebook Walkthrough

### 1. Constraints (`SQL_Constrains.sqlnb`)

This notebook shows how MySQL protects data quality.

1. **Create the database and tables** with primary keys, foreign keys, unique, not null, check, and default constraints. Table and column comments are also added.
2. **Insert records** into both tables.
3. **Test the constraints** with invalid data. These statements are expected to fail:
   - A duplicate department name, which violates the unique constraint.
   - A negative salary, which violates the check constraint.
   - A missing employee name, which violates the not null constraint.
4. **Modify the existing table** by adding an `email` column, adding a unique constraint, and setting a default value for `department_id`.
5. **Insert records** that use the new column and default value.
6. **Drop constraints**: the unique constraint on `email` is dropped by name. The check constraint on `salary` is removed by re-declaring the column with `MODIFY`.
7. **Verify** the results by querying both tables.

### 2. Joins (`Join.sqlnb`)

This notebook combines rows from `employees` and `departments`.

| Join type | What it returns | Result in this dataset |
|---|---|---|
| `INNER JOIN` | Only rows with a matching department on both sides | Employees who belong to a department |
| `LEFT JOIN` | All employees, with department data where it exists | Includes employees who have no department |
| `RIGHT JOIN` | All departments, with employee data where it exists | Includes departments with no employees |
| `CROSS JOIN` | Every possible pairing of employees and departments | Employees multiplied by departments |
| `UNION` of `LEFT` and `RIGHT` joins | Every employee and every department | Simulates a `FULL JOIN`, which MySQL does not support directly |

The notebook ends with an indexing section. It uses `SHOW INDEX` to show that a primary key or unique constraint creates an index automatically.

### 3. Built-in Functions (`Built_in_functions.sqlnb`)

This notebook uses MySQL functions to transform and analyze employee data.

1. **Insert additional records** so the queries return more meaningful results.
2. **String functions** to change and extract text from names and email addresses.
3. **Numeric functions** to round and compare salaries.
4. **Date functions** to extract parts of join dates and calculate elapsed time.
5. **Aggregate functions** to total, average, and count salaries by department.
6. **Combined queries** that filter by date and name patterns, and group employees by department.

---

## Functions and Methods Reference

This section explains each function used in the project, what it does, and why it was used.

### String functions

| Function | What it does | Why it is used in this project |
|---|---|---|
| `UPPER(name)` | Converts text to uppercase | Shows names in a consistent format and demonstrates text transformation. |
| `LEFT(name, 3)` | Returns the first 3 characters | Extracts a short name prefix, similar to a code or abbreviation. |
| `LOCATE('@', email)` | Returns the position of the `@` symbol | Finds where the domain starts in an email address. |
| `SUBSTRING(email, position)` | Returns text from a given position to the end | Combined with `LOCATE`, it extracts the domain from an email address. |
| `LIKE 'T%'` | Matches text that follows a pattern (`%` means any characters) | Selects employees whose names start with a given letter. |

### Numeric functions

| Function | What it does | Why it is used in this project |
|---|---|---|
| `ROUND(salary, -3)` | Rounds to the nearest thousand | Simplifies large salary figures for comparison. A negative precision rounds to the left of the decimal point: `-3` for thousands, `-2` for hundreds. |
| `SQRT(salary)` | Returns the square root | Demonstrates a mathematical function on a numeric column. |
| `ABS(salary - 60000)` | Returns the absolute value of the difference | Shows how far each salary is from a benchmark, regardless of whether it is above or below it. |

### Date functions

| Function | What it does | Why it is used in this project |
|---|---|---|
| `YEAR(join_date)` | Returns the year | Groups or reports employees by the year they joined. |
| `MONTH(join_date)` | Returns the month number | Shows the joining month for each employee. |
| `DATEDIFF(CURRENT_DATE, join_date)` | Returns the number of days between two dates | Calculates how long each employee has been with the company. |
| `DATE_FORMAT(join_date, '%d-%b-%Y')` | Formats a date as text | Displays dates in a readable style, such as `15-Jan-2024`. |
| `DATE_SUB(CURRENT_DATE, INTERVAL 6 MONTH)` | Subtracts a period from a date | Defines a moving window, such as employees who joined in the last six months. |
| `CURRENT_DATE` | Returns today's date | Provides a reference point for date calculations. |

### Aggregate functions

| Function | What it does | Why it is used in this project |
|---|---|---|
| `SUM(salary)` | Adds values together | Calculates total salary expenditure. |
| `AVG(salary)` | Calculates the average | Finds the average salary for a department. |
| `MAX(salary)` and `MIN(salary)` | Return the highest and lowest values | Identifies the salary range within a department. |
| `COUNT(*)` | Counts rows | Counts the employees in each department. |
| `GROUP_CONCAT(name)` | Joins values from several rows into one list | Produces a comma-separated list of employees for each department. |

### Query clauses used with these functions

| Clause | Purpose |
|---|---|
| `WHERE` | Filters rows before results are calculated, for example `WHERE department_id = 2`. |
| `GROUP BY` | Splits rows into groups so that an aggregate function is calculated for each group. |

### Join operations

| Operation | Purpose |
|---|---|
| `INNER JOIN` | Keeps only the rows that match on both sides. |
| `LEFT JOIN` | Keeps all rows from the left table, even when there is no match on the right. |
| `RIGHT JOIN` | Keeps all rows from the right table, even when there is no match on the left. |
| `CROSS JOIN` | Pairs every row from one table with every row from the other. |
| `UNION` | Combines the results of two queries and removes duplicate rows. Used here to simulate `FULL JOIN`. |

### Constraints and table definition

| Keyword | Purpose |
|---|---|
| `PRIMARY KEY` | Uniquely identifies each row. Cannot be null. |
| `AUTO_INCREMENT` | Generates a new number automatically for each inserted row. |
| `FOREIGN KEY ... REFERENCES` | Requires a value to exist in the referenced table, which links `employees` to `departments`. |
| `UNIQUE` | Prevents duplicate values in a column. |
| `NOT NULL` | Requires a value in the column. |
| `CHECK (salary > 0)` | Rejects values that do not meet the condition. |
| `DEFAULT (CURRENT_DATE)` | Fills in a value automatically when none is provided. |
| `COMMENT` | Documents the purpose of a table or column. |
| `ALTER TABLE ... ADD COLUMN` | Adds a column to an existing table. |
| `ALTER TABLE ... ADD CONSTRAINT` | Adds a constraint to an existing table. |
| `ALTER TABLE ... MODIFY` | Changes a column definition. Used here to set a default and to remove the check constraint. |
| `ALTER TABLE ... DROP CONSTRAINT` | Removes a named constraint. |
| `SHOW INDEX` | Displays the indexes on a table. |

---

## Screenshots

The following outputs were produced by running the notebooks in MySQL.

**Constraint tests (`SQL_Constrains.sqlnb`)**

![Constraint violation errors](docs/screenshots/constraint-errors.png)

**INNER JOIN output (`Join.sqlnb`)**

![INNER JOIN output](docs/screenshots/inner-join.png)

**LEFT JOIN output (`Join.sqlnb`)**

![LEFT JOIN output](docs/screenshots/left-join.png)

**RIGHT JOIN output (`Join.sqlnb`)**

![RIGHT JOIN output](docs/screenshots/right-join.png)

**Simulated FULL JOIN output (`Join.sqlnb`)**

![Simulated FULL JOIN output](docs/screenshots/full-join.png)

**String and numeric functions (`Built_in_functions.sqlnb`)**

![String and numeric function output](docs/screenshots/string-numeric-functions.png)

**Date and aggregate functions (`Built_in_functions.sqlnb`)**

![Date and aggregate function output](docs/screenshots/date-aggregate-functions.png)

---

## Key Learning Outcomes

- Designing relational tables with primary and foreign keys.
- Protecting data quality with unique, not null, check, and default constraints.
- Modifying existing tables without losing data.
- Retrieving related data across tables with different join types.
- Simulating unsupported features, such as `FULL JOIN`, with standard SQL.
- Transforming, calculating, and summarizing data with built-in functions.

---

## Author

**Tandrima Nandy**

## License

This project was created for educational purposes.
