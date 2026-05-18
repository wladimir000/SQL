# Introduction to SQL

---

## Learning Objectives

By the end of this lesson, you will be able to:

1. Explain what a relational database is and why SQL is used to query it
2. Write basic `SELECT` queries to retrieve data from a table
3. Filter rows using `WHERE` with conditions and logical operators
4. Combine data from multiple tables using `JOIN`
5. Summarise data using aggregate functions (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`)
6. Group and filter grouped results using `GROUP BY` and `HAVING`
7. Sort and limit results using `ORDER BY` and `LIMIT`
8. Recall the mandatory order of SQL clauses in a query

---

## Overview

| Block | Topic | 
|-------|-------|
| 1 | Databases & SQL — the big picture |
| 2 | `SELECT` & `FROM` — reading data | 
| 3 | `WHERE` — filtering rows | 
| 4 | `JOIN` — combining tables | 
| 5 | Aggregate functions | 
| 6 | `GROUP BY` & `HAVING` | 
| 7 | `ORDER BY` & `LIMIT` | 
| 8 | Query order & wrap-up | 
| 9 | Guided practice | 
---


## 1 — Databases & SQL: The Big Picture

### What is a Relational Database?

A **relational database** stores data as a collection of **tables** — think of each table like a single sheet in a well-organised spreadsheet. Each table has:

- **Columns** — the attributes (e.g. `name`, `age`, `city`)
- **Rows** — individual records (e.g. one customer, one order, one pet)

Tables are linked to each other through **keys**. A **primary key** (`PK`) is a column that uniquely identifies every row in a table. A **foreign key** (`FK`) in one table references the primary key of another — this is the "relational" part.

> **Analogy:** Imagine a vet clinic. Pets are in one table, owners in another. The pets table has an `owner_id` column (FK) that matches the `id` column (PK) in the owners table. This prevents storing the full owner address on every pet row.

### What is SQL?

**SQL** (Structured Query Language) is the standard language for talking to a relational database. You write a **query** — a precise instruction — and the database engine returns exactly the data you asked for.

SQL is used by:
- Data scientists retrieving data for analysis
- Engineers reading and writing application data
- Analysts building dashboards and reports

### PostgreSQL & DBeaver

We are using **PostgreSQL** — one of the most widely-used open-source relational databases. We connect to it via **DBeaver**, a free graphical tool. All queries in this lesson are written in DBeaver's SQL editor and run with `Ctrl + Enter`.

---

---

## 2 — `SELECT` & `FROM`: Reading Data

### The Core Query

Every SQL query begins by answering two questions:

1. **What columns do you want?** → `SELECT`
2. **Which table are they in?** → `FROM`

```sql
SELECT column_name
FROM table_name;
```

### Selecting Multiple Columns

```sql
-- Select specific columns separated by commas
SELECT first_name, last_name, age
FROM patients;
```

### Selecting All Columns

```sql
-- The * wildcard means "give me everything"
SELECT *
FROM patients;
```

> **When to use `*`:** Great for exploring a new table. In production queries, always name your columns explicitly — it is clearer and faster.

### Removing Duplicates with `DISTINCT`

```sql
-- Return only unique values in a column
SELECT DISTINCT species
FROM pets;
```

> **Key takeaway:** `SELECT` decides *which columns* you see. `DISTINCT` removes duplicate rows from the result.

---

---

## 3 — `WHERE`: Filtering Rows

### Why Filter?

Real tables have millions of rows. You almost never want all of them. `WHERE` lets you describe exactly which rows to return.

```sql
SELECT column_name
FROM table_name
WHERE condition;
```

### Comparison Operators

| Operator | Meaning |
|----------|---------|
| `=` | Equal to |
| `<>` or `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

```sql
-- Get all patients who are female
SELECT *
FROM patients
WHERE gender = 'female';
```

### Combining Conditions

Use `AND` and `OR` to chain multiple conditions:

```sql
-- Male patients aged between 20 and 50
SELECT *
FROM patients
WHERE gender = 'male'
  AND age >= 20
  AND age <= 50;
```

A cleaner way to express a range:

```sql
-- BETWEEN is inclusive on both ends
SELECT *
FROM patients
WHERE gender = 'male'
  AND age BETWEEN 20 AND 50;
```

### Matching a List with `IN`

```sql
-- Get patients from specific cities
SELECT *
FROM patients
WHERE city IN ('Berlin', 'Hamburg', 'Munich');
```

### Pattern Matching with `LIKE`

```sql
-- Names that start with 'A' (% means "any characters")
SELECT *
FROM patients
WHERE first_name LIKE 'A%';
```

> **Key takeaway:** `WHERE` filters *rows*. It runs before any aggregation, so it operates on raw individual records.

---

---

## 4 — `JOIN`: Combining Tables

### Why Join?

In a relational database, related data lives in *separate* tables to avoid repetition. A `JOIN` stitches tables back together for a query by matching rows on a shared key.

### INNER JOIN — Only Matching Rows

Returns rows that have a match in **both** tables. Rows with no match are excluded.

```sql
SELECT pets.name, owners.first_name, owners.city
FROM pets
INNER JOIN owners ON pets.owner_id = owners.id;
```

> **Analogy:** Two guest lists for a party. `INNER JOIN` gives you people who appear on *both* lists.

**Tip — use table aliases to keep things readable:**

```sql
-- p is an alias for pets, o is an alias for owners
SELECT p.name, o.first_name, o.city
FROM pets p
INNER JOIN owners o ON p.owner_id = o.id;
```

### LEFT JOIN — All Rows from the Left Table

Returns **every row from the left table**, plus matching rows from the right. Where there is no match, the right-side columns are `NULL`.

```sql
-- All pets, even if their owner is not in the owners table
SELECT p.name, o.first_name
FROM pets p
LEFT JOIN owners o ON p.owner_id = o.id;
```

### FULL JOIN — All Rows from Both Tables

Returns all rows from both tables. `NULL` fills in wherever there is no match on either side.

```sql
SELECT p.name, o.first_name
FROM pets p
FULL JOIN owners o ON p.owner_id = o.id;
```

### Visual Summary of Join Types

```
Table A:  [ 1, 2, 3 ]
Table B:  [ 2, 3, 4 ]

INNER JOIN  →  [ 2, 3 ]           (only matches)
LEFT JOIN   →  [ 1, 2, 3 ]        (all of A, NULLs for 1)
FULL JOIN   →  [ 1, 2, 3, 4 ]     (everything, NULLs where no match)
```

> **Key takeaway:** Always join on a **key** column — usually a primary key / foreign key pair. Joining on a non-unique column like `name` can create duplicates or give wrong results.

---

---

## 5 — Aggregate Functions

### What is an Aggregate?

An **aggregate function** collapses many rows into a single summary value.

| Function | What it returns |
|----------|----------------|
| `COUNT(*)` | Number of rows |
| `COUNT(column)` | Number of non-NULL values in a column |
| `SUM(column)` | Total of all values |
| `AVG(column)` | Mean value |
| `MAX(column)` | Largest value |
| `MIN(column)` | Smallest value |

### Examples

```sql
-- How many patients are there in total?
SELECT COUNT(*) AS total_patients
FROM patients;

-- What is the average age of all patients?
SELECT AVG(age) AS average_age
FROM patients;

-- What is the highest number of cases recorded on any date?
SELECT MAX(cases) AS peak_cases
FROM records;
```

### Naming Your Output with `AS`

`AS` gives a column in the result a readable label (called an **alias**):

```sql
SELECT COUNT(*) AS number_of_pets, AVG(age) AS average_age
FROM pets;
```

> **Key takeaway:** Aggregate functions summarise data. They are almost always paired with `GROUP BY` (next block) to compute summaries *per group*, not just for the entire table.

---

---

## 6 — `GROUP BY` & `HAVING`

### Why GROUP BY?

`GROUP BY` splits the table into groups and applies an aggregate function to **each group separately**.

```sql
SELECT gender, COUNT(*) AS total_cases
FROM patients
GROUP BY gender;
```

This returns one row per unique gender, showing the count for each.

### Multiple Grouping Columns

```sql
-- Count cases broken down by gender AND age group
SELECT gender, age_group, SUM(cases) AS total_cases
FROM records
GROUP BY gender, age_group;
```

> **Rule:** Every column in `SELECT` that is *not* inside an aggregate function **must** appear in `GROUP BY`.

### Filtering Groups with `HAVING`

`WHERE` filters individual rows *before* grouping. `HAVING` filters the *grouped results* — it can reference aggregate values.

```sql
-- Only show dates where total cases exceeded 80,000
SELECT record_date, SUM(cases) AS daily_total
FROM records
GROUP BY record_date
HAVING SUM(cases) > 80000;
```

**WHERE vs HAVING at a glance:**

| | Runs | Filters |
|---|---|---|
| `WHERE` | Before `GROUP BY` | Individual rows |
| `HAVING` | After `GROUP BY` | Grouped results / aggregates |

---

---

## 7 — `ORDER BY` & `LIMIT`

### Sorting with ORDER BY

Results from a database have no guaranteed order unless you ask for one.

```sql
-- Sort patients by age, youngest first
SELECT first_name, age
FROM patients
ORDER BY age ASC;

-- Sort by age, oldest first
SELECT first_name, age
FROM patients
ORDER BY age DESC;

-- Sort by multiple columns
SELECT gender, age_group, SUM(cases) AS total
FROM records
GROUP BY gender, age_group
ORDER BY gender ASC, total DESC;
```

### Limiting Results with LIMIT

```sql
-- Return only the top 3 results
SELECT record_date, SUM(cases) AS daily_total
FROM records
GROUP BY record_date
ORDER BY daily_total DESC
LIMIT 3;
```

> **Key takeaway:** `LIMIT` is great for previewing large tables or finding top/bottom N records. Always pair it with `ORDER BY` — otherwise the "top 3" is arbitrary.

---

---

## 8 — The Mandatory Query Order

SQL clauses **must appear in this fixed order** in every query. You cannot rearrange them.

```
1. SELECT      ← what columns to return
2. FROM        ← which table (and any JOINs)
3. WHERE       ← filter individual rows
4. GROUP BY    ← group the filtered rows
5. HAVING      ← filter the groups
6. ORDER BY    ← sort the result
7. LIMIT       ← cap the number of rows returned
```

Not every clause is required. The only mandatory ones are `SELECT` and `FROM`. Everything else is optional — but when used, they must appear in the order above.

### Full Example — Putting it all together

```sql
-- Which gender + age group combinations had more than 10,000 cases,
-- and what were the top 5 by total?

SELECT gender, age_group, SUM(cases) AS total_cases
FROM records r
INNER JOIN demographics d ON r.demographic_id = d.id
WHERE record_date >= '2020-01-01'
GROUP BY gender, age_group
HAVING SUM(cases) > 10000
ORDER BY total_cases DESC
LIMIT 5;
```

---

---

## 9 — Guided Practice

## Access your database with DBeaver

You need to download [DBeaver](https://dbeaver.io). This is a free multi-platform database tool for developers, database administrators, analysts and all people who need to work with databases. 

- Open DBeaver and click on the little icon that looks like an electrical-plug with a plus (new connection).
- Select `PostgreSQL` as database.
- The required information to set up the connection (i.e. the credentials) will be shared through slack. Please update these connection Settings in DBeaver:
    - `Host`
    - `Database`
    - `User`
    - `Password`
    - `Port` (should be both times the same number already)
- click on `Test Connection ...`
    - if connection is not causing an error --> Finish
    - otherwise check all your copy/pasted information again (maybe you copied some spaces...)

Sometimes DBeaver will tell you that an additional driver is needed for the connection. In that case you can click on download / install and it should work afterwards.

The configuration should look something like this:
![setup_figure](../images/0.1_database_setup.png)

If the setup worked, on the left side of DBeaver you should see the newly created connection (if you didn't give a custom name it will be called postgres). If you click on it (i.e. the little arrow next to it) you can expand the path:"postgres" --> "databases" --> "postgres" -->"schemas" --> "introduction" --> "tables".

![figure](../images/0.2_database_connection.png)

Now let's have a look at our data!

## SQL Queries

First, we need a file (SQL-Script) in which we write our queries. To create such a file, right click on the Schema you are interested in (for now, use 'introduction' please), select 'SQL-Editor' --> "new SQL script".

Into this script you can now write your Queries, and run them by clicking on the little yellow arrow (or using control + enter).

- **Schema**: 

    We are using one database with different schemas so first we have to choose the right one, (use quotes):
    ```SQL
    SET SCHEMA 'schema_name'; 
    ```

---
- **SELECT FROM**

    The basic command is:
    ```SQL
    SELECT the_data FROM table_name
    ```
   
    - select more than 1 columns with:
      ```SQL
      SELECT column_name_1, column_name_2 FROM table_name
      ```
   
    - select all columns
      ```SQL
      SELECT * FROM table_name
      ```
    - select unique values with:
      ```SQL
      SELECT DISTINCT column_name_1 FROM table_name
      ```

---
- **WHERE**
    Sometimes we want to retrieve only a subset of the data. In those cases, we use the WHERE keyword. 

    ```SQL
    SELECT column_name
    FROM table_name
    WHERE condition
    ```

    `Condition` represents how we want the data to be filtered.

    > **Exercise 1:** 
    > Explore all tables in the schema Introduction and use SQL to:
    > - get all cases for women
    > - get all cases for men between 20 and 50

----
- **JOINING TABLES**
    (inner join is default)

    ```SQL
    SELECT t1.name, t2.something FROM table1 t1
    INNER JOIN table2 t2 ON t1.key1 = t2.key2
    ```

    > **Exercise 2:** now with nice names (i.e. replace the id's with the respective values form the other tables)!
    > - get all cases for women
    > - get all cases for men between 20 and 50

---
- **ORDER BY**
    
    Sort by one or more columns

    ```SQL
    SELECT column_name
    FROM table_name
    WHERE condition
    ORDER BY column_name ASC
    ```
    
    The options are `ASC` and `DESC`.

    > **Exercise 3:** 
    > - get all cases for women, order them by age-groups ascending
    > - get all cases for men between 20 and 50, order them by record_date descending

---
- **MATHEMATICAL FUNCTIONS**

    eg. SUM ,AVG, COUNT, MAX, MIN

    > **Exercise 4:** 
    > - get average number of cases for women
    > - get maximum number of cases for men

---
- **GROUP BY**
    
    same as in Pandas

    ```SQL
    SELECT column_name_1, MAX(column_name_2) 
    FROM table
    GROUP BY column_name_1
    ```

    > **Exercise 5:** 
    > - get sum of cases per gender per age group

---
- **HAVING**
    
    The WHERE keyword is always used before GROUP BY. 

    HAVING is used to filter based on the result of a function.

    Eg. only include countries with more than 5 customers:

    ```SQL
    SELECT COUNT(column_name_2), column_name_1
    FROM table
    GROUP BY column_name_1
    HAVING COUNT(column_name_2) > 5; 
    ```

    > **Exercise 6:** 
    > - Get all the dates with more then 80,000 cases.
---

### General order of SQL Commands:
SQL - Queries need to stated in this specific order. You can not change the sequence.
1. SELECT 
1. FROM
1. WHERE
1. GROUP BY
1. HAVING
1. ORDER BY
1. LIMIT


---
## Resources:

https://en.wikipedia.org/wiki/Database

https://www.c-sharpcorner.com/UploadFile/65fc13/types-of-database-management-systems/

https://www.postgresqltutorial.com/postgresql-create-table/

https://theartofpostgresql.com/blog/2019-09-sql-joins/


---

## Resources

- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)
- [SQL Joins explained visually](https://theartofpostgresql.com/blog/2019-09-sql-joins/)
- [PostgreSQL Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
- [W3Schools SQL Reference](https://www.w3schools.com/sql/)

---

*Next: head to the practice notebook — [At the Vet](../SQL_Exercises/Exercise_petsowners.md) — to apply everything you've learned today.*
