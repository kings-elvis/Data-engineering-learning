# Introduction to SQL

## Course Information

- **Platform:** DataCamp
- **Learning Path:** Associate Data Engineer in SQL
- **Course:** Introduction to SQL
- **Status:** Completed
- **Level:** Beginner

## 1. What is SQL?

SQL (Structured Query Language) is a language used to communicate with relational databases.

It allows users to retrieve, organise, filter and manipulate data stored in database tables.

SQL is an important skill in Data Engineering because data engineers work with databases to store, process and retrieve data.

## 2. Relational Databases

A relational database organises information into tables.

A table consists of:

- **Rows:** Individual records in a table.
- **Columns:** Attributes or properties describing each record. Also known as fields
- **Data types:** Define the kind of information a column can store.

For example, an employees table could contain employee IDs, names, departments and salaries.

## 3. Database Schemas

A schema describes the organisation and structure of a database.

It defines how database objects, such as tables and views, are organised.

Schemas help maintain order and make databases easier to manage.

## 4. Naming Rules

Database objects should have meaningful and consistent names.

Good naming practices include:

- Using descriptive names.
- Avoiding spaces.
- Maintaining consistency.
- Avoiding reserved SQL keywords as object names.
- Using underscores in place of spaces.

Example:

`employee_records` is clearer than `table1`.

## 5. Data Types

Data types specify the kind of data that can be stored in a database column.

Common SQL data types include:

| Data type | Purpose                           | Example      |
| --------- | --------------------------------- | ------------ |
| INTEGER   | Whole numbers                     | 25           |
| DECIMAL   | Decimal numbers                   | 125.50       |
| NUMERIC   | Exact decimal values              | 125.50       |
| FLOAT     | Approximate floating-point values | 125.56789    |
| VARCHAR   | Variable-length text              | 'Elvis'      |
| DATE      | Calendar dates                    | '2026-11-09' |
| BOOLEAN   | True or false values              | TRUE         |

Choosing appropriate data types helps maintain data consistency and accuracy.

## 6. Basic SQL Query Structure

SQL uses keywords to communicate instructions to a database.

### SELECT

Specifies the columns to retrieve.

```sql
SELECT name, department
FROM employees;
```

### FROM

Specifies the table from which data is retrieved.

```sql
SELECT *
FROM employees;
```

The asterisk (`*`) selects all columns.  
It is sometimes referred to as a wild card

### AS

Creates an alias for a column or table in a query result.

```sql
SELECT salary AS employee_salary
FROM employees;
```

### DISTINCT

Returns unique values, eliminating duplicates from the query result.

```sql
SELECT DISTINCT department
FROM employees;
```

### VIEW

A view is a virtual table based on a saved SQL query.

It allows users to access selected data without repeatedly writing the same query.

Example:

```sql
CREATE VIEW employee_departments AS
SELECT DISTINCT department
FROM employees;
```

## 7. SQL Keywords

SQL keywords are reserved words that perform specific functions in a query.

Examples include:

- SELECT
- FROM
- AS
- DISTINCT
- CREATE
- VIEW

SQL keywords are generally written in uppercase for readability, although SQL is commonly case-insensitive for keywords.

## 8. Why SQL Matters in Data Engineering

SQL is essential in Data Engineering because it helps engineers:

1. Retrieve information from databases.
2. Organise and manage structured data.
3. Filter and analyse records.
4. Transform data for further processing.
5. Support data pipelines and reporting systems.

## 9. Practical Application to My DC Power Monitoring Project

The concepts learned in this course will help me extend my existing DC Power Monitoring System.

Instead of relying only on CSV files, I can eventually store electrical measurements in a relational database.

A possible measurements table could contain:

| Column    | Data type      |
| --------- | -------------- |
| id        | INTEGER        |
| voltage   | NUMERIC        |
| current   | NUMERIC        |
| power     | NUMERIC        |
| timestamp | DATE/TIMESTAMP |

SQL queries could then retrieve measurements, calculate summaries and identify unusual readings.

## 10. Key Takeaways

- SQL is used to communicate with relational databases.
- Databases organise information into tables.
- Tables contain rows and columns.
- Schemas describe database organisation.
- Data types determine what information columns can store.
- SQL keywords perform specific operations.
- SELECT and FROM form the foundation of basic data retrieval.
- AS creates aliases, while DISTINCT retrieves unique values.
- Views provide reusable, virtual representations of query results.

**Learning milestone:** Successfully completed the Introduction to SQL course on DataCamp.

## 11. Aggregate Functions and Grouping

### 11.1 Aggregate Functions

Aggregate functions perform calculations on a set of rows and return a single result.

Common aggregate functions include:

| Function | Purpose                        |
| -------- | ------------------------------ |
| COUNT()  | Counts rows or non-NULL values |
| SUM()    | Calculates the total           |
| AVG()    | Calculates the average         |
| MIN()    | Finds the minimum value        |
| MAX()    | Finds the maximum value        |

Example:

```sql
SELECT COUNT(*)
FROM world;
```

This counts all rows in the world table.

`COUNT(*)` counts rows, while `COUNT(column_name)` counts only non-NULL values in the specified column.

### 11.2 GROUP BY

`GROUP BY` groups rows that have the same value in a specified column.

It is commonly used with aggregate functions.

Example:

```sql
SELECT continent, COUNT(*)
FROM world
GROUP BY continent;
```

This returns the number of countries in each continent.

Without `GROUP BY`, an aggregate function such as `COUNT(*)` would return one result for the entire table.

### 11.3 WHERE and HAVING

Both `WHERE` and `HAVING` are used to filter data, but they operate at different stages.

- `WHERE` filters individual rows before grouping.
- `HAVING` filters groups after grouping.

Example using WHERE:

```sql
SELECT name, population
FROM world
WHERE population > 50000000;
```

This retrieves countries with populations greater than 50 million.

Example using HAVING:

```sql
SELECT continent, COUNT(*)
FROM world
GROUP BY continent
HAVING COUNT(*) > 20;
```

This retrieves continents containing more than 20 countries.

### 11.4 Combining WHERE, GROUP BY and HAVING

These clauses can be combined to perform more specific queries.

Example:

```sql
SELECT continent, COUNT(*)
FROM world
WHERE population > 5000000
GROUP BY continent
HAVING COUNT(*) > 10;
```

Explanation:

1. `FROM` identifies the table.
2. `WHERE` selects countries with populations above 5 million.
3. `GROUP BY` groups the selected countries by continent.
4. `HAVING` retains continents with more than 10 qualifying countries.
5. `SELECT` displays the continent and its corresponding count.

### 11.5 Logical SQL Query Execution Order

The logical processing order of a typical SQL query is:

1. FROM
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT
6. DISTINCT
7. ORDER BY
8. LIMIT

This order helps explain why WHERE filters rows before grouping, while HAVING filters groups after aggregation.

It represents logical query processing, not necessarily the physical execution order chosen by the database engine.

### 11.6 Practical Application

In my DC Power Monitoring System, aggregate functions and grouping could help analyse historical electrical measurements.

For example, if measurements are stored in a database, SQL could calculate:

- Average voltage recorded during a monitoring period.
- Maximum current recorded.
- Total number of measurements.
- Average power consumption over different time intervals.

These operations would help transform raw sensor readings into useful information for monitoring and analysis.

## 12. Practical SQL: Filtering, Aggregation and Grouping

This section reinforces how SQL filters individual records, calculates aggregate values and groups related records.

### 12.1 WHERE vs HAVING

- `WHERE` filters individual rows before grouping.
- `HAVING` filters groups after aggregation.

Example: Find countries with populations above 20 million.

```sql
SELECT name, population
FROM world
WHERE population > 20000000;
```

Example: Find continents with total populations above 1 billion.

```sql
SELECT continent, SUM(population)
FROM world
GROUP BY continent
HAVING SUM(population) > 1000000000;
```

### 12.2 Aggregate Functions

| Function | Purpose                  |
| -------- | ------------------------ |
| COUNT()  | Counts records           |
| SUM()    | Calculates a total       |
| AVG()    | Calculates an average    |
| MIN()    | Finds the smallest value |
| MAX()    | Finds the largest value  |

Examples:

```sql
SELECT COUNT(*)
FROM world;

SELECT SUM(population)
FROM world
WHERE continent = 'Africa';

SELECT AVG(gdp)
FROM world
WHERE continent = 'Asia';

SELECT MIN(population)
FROM world;
```

### 12.3 GROUP BY

`GROUP BY` combines rows with matching values into groups.

Example: Count countries in each continent.

```sql
SELECT continent, COUNT(*)
FROM world
GROUP BY continent;
```

Example: Calculate total GDP for each continent.

```sql
SELECT continent, SUM(gdp)
FROM world
GROUP BY continent;
```

### 12.4 Combining WHERE, GROUP BY and HAVING

These clauses can work together.

Example: Find continents with more than five countries whose populations exceed 20 million.

```sql
SELECT continent, COUNT(*)
FROM world
WHERE population > 20000000
GROUP BY continent
HAVING COUNT(*) > 5;
```

Execution order:

1. FROM
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT
6. ORDER BY

### 12.5 Common Mistakes

1. Using `HAVING` to filter individual countries instead of `WHERE`.
2. Using `COUNT()` when the task requires adding values with `SUM()`.
3. Forgetting `GROUP BY` when calculating results for each continent.
4. Placing aggregate functions such as `SUM()` and `AVG()` inside `WHERE`.
5. Forgetting to select the grouping column when it is needed to identify each result.

### 12.6 Key Takeaways

- Use `WHERE` for individual records.
- Use `GROUP BY` to create groups.
- Use `HAVING` to filter aggregated groups.
- Choose aggregate functions according to the calculation required.
- Always identify whether a question asks for one overall result or separate results per group.

_By Elvis K_
