# Day 01 - Getting Started with DuckDB

## Objective

Set up DuckDB locally and understand how it works with Python and SQL.

## What I Did

* Created a GitHub repository for documenting my DuckDB learning journey.
* Set up a local project folder in VS Code.
* Installed the DuckDB Python package.
* Created and executed my first DuckDB script.
* Successfully ran a SQL query through DuckDB using Python.

## First DuckDB Query

```python
import duckdb

result = duckdb.sql("""
    SELECT 'Hello DuckDB' AS message;
""")

print(result)
```

## Key Learnings

### DuckDB is not just a database

My initial assumption was that DuckDB was mainly a lightweight database for storing data locally.

After exploring it further, I learned that its biggest strength is its ability to query and analyse data directly using SQL without requiring a traditional database server.

### DuckDB can execute SQL directly

The first query did not require any tables or files.

```sql
SELECT 'Hello DuckDB' AS message;
```

This helped me understand that DuckDB is acting as the SQL engine, executing the query and returning the result immediately.

### DuckDB and Python work together

Python is used to send instructions.

DuckDB is responsible for understanding and executing the SQL.

A simplified view:

Python → DuckDB → SQL Execution → Result

### DuckDB vs Semantic Models

A useful concept I explored today was the difference between data processing and business logic.

DuckDB focuses on:

* Reading data
* Running SQL
* Aggregating and transforming data

Semantic Models focus on:

* Relationships
* Measures
* Business definitions
* Reporting logic

## Reflection

Today was mainly about understanding where DuckDB fits within the analytics workflow.

As someone coming from a Finance and Power BI background, I can see DuckDB sitting between raw data files and reporting tools, providing a lightweight way to analyse data using SQL.

## Next Steps

* Read data from a CSV file
* Run filtering and aggregation queries
* Explore how DuckDB can support finance analytics workflows
* Compare DuckDB workflows with Excel and Power Query
