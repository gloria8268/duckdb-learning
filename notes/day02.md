# DuckDB Semantic Layer Project - Day 2

## Goal

Understand how data moves from Python and DLT into DuckDB, and verify that the ingestion pipeline works end-to-end.

---

## Architecture Overview

Python Resources
↓
DLT Pipeline
↓
DuckDB Database File (.duckdb)
↓
Schemas (bronze, staging, intermediate, marts)
↓
SQL Querying

---

## Key Learnings

### 1. What is DuckDB?

DuckDB is an embedded analytical database that runs locally inside Python, CLI, or BI tools. It stores data in a `.duckdb` file and allows SQL queries without requiring a separate database server.

Think of it as:

Excel Workbook (.xlsx)
↓
becomes
DuckDB Database (.duckdb)

The database file can contain multiple schemas and tables.

---

### 2. What is DLT?

DLT is responsible for loading data into the destination database.

Responsibilities:

* Execute resource functions
* Collect generated rows
* Load data into DuckDB
* Track pipeline metadata

DLT itself is not the database.

---

### 3. What are Resources?

The `resources` folder defines how data is generated.

Example:

customers()
↓
yield row 1
yield row 2
yield row 3
...

These functions do not write data by themselves.

Data is only loaded when:

pipeline.run(...)

is executed.

---

### 4. Understanding `write_disposition="replace"`

Replace means:

Delete previous data
↓
Generate new rows
↓
Reload table

Purpose:

* Keep demo data small
* Avoid duplicated records
* Ensure deterministic testing

---

### 5. Understanding `yield`

The `for` loop iterates through records and generates rows one by one.

Python Resource
↓
yield dictionary
↓
DLT receives rows
↓
DuckDB stores rows

The iteration happens inside the Python function, not inside DLT.

---

### 6. Understanding Schemas

The database contains:

* bronze
* staging
* intermediate
* marts
* main

`main` was empty, which initially caused confusion.

Tables were actually stored under:

bronze.customers
bronze.orders
bronze.products
bronze.stores
bronze.order_items

---

### 7. First Successful DuckDB Query

Connected to:

./data/mds_duckdb_semantic_layer.duckdb

Executed:

SELECT *
FROM bronze.customers
LIMIT 5;

Successfully returned customer data.

This confirmed:

Python
↓
DuckDB Connection
↓
Database File
↓
Schema
↓
SQL Query
↓
Results

Everything worked end-to-end.

---

## Biggest Realisation

DuckDB is not the final goal.

The real pipeline is:

Raw Data
↓
Bronze
↓
Staging
↓
Intermediate
↓
Marts
↓
Semantic Layer
↓
Dashboard / Analysis

The next learning phase will focus on how raw tables are transformed into dimensions, facts, and business-ready analytical models.
