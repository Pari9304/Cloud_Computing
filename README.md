# PySpark Projects

## Overview

This repository contains a collection of PySpark projects demonstrating fundamental and intermediate DataFrame operations used in Big Data Analytics and Data Engineering.

The notebooks cover data ingestion, schema management, data transformation, filtering, aggregation, and joining datasets using PySpark.

---

## Tools & Technologies

- Python
- PySpark
- Apache Spark
- Google Colab
- CSV Files

---

## Skills Demonstrated

- Big Data Processing
- Data Cleaning
- Data Transformation
- Data Aggregation
- Data Filtering
- Relational Data Analysis
- Distributed Data Processing
- DataFrame Operations
- Spark SQL Concepts

---

## Project Files

### 1. PySpark DataFrame Basics

**File:** `pyspark_dataframe_basics.ipynb`

#### Concepts Covered

- Installing PySpark
- Creating Spark Sessions
- Reading CSV Files
- Schema Inference
- Data Type Inspection
- Data Exploration
- Summary Statistics

#### Functions Used

- SparkSession
- read.csv()
- printSchema()
- describe()
- summary()

---

### 2. PySpark DataFrame Transformations

**File:** `pyspark_dataframe_transformations.ipynb`

#### Concepts Covered

- Selecting Columns
- Adding New Columns
- Dropping Columns
- Renaming Columns
- Displaying Records

#### Functions Used

- select()
- withColumn()
- drop()
- withColumnRenamed()
- show()

---

### 3. PySpark Filter Operations

**File:** `pyspark_filter_operations.ipynb`

#### Concepts Covered

- Row Filtering
- Conditional Queries
- Logical Operators
- Comparison Operators
- Data Collection

#### Functions Used

- filter()
- select()
- collect()

#### Operators Used

- AND (&)
- OR (|)
- NOT (~)
- ==, !=, >, <

---

### 4. PySpark GroupBy & Aggregations

**File:** `pyspark_groupby_aggregations.ipynb`

#### Concepts Covered

- Data Grouping
- Aggregate Functions
- Sorting Results
- KPI Calculations

#### Functions Used

- groupBy()
- count()
- sum()
- avg()
- min()
- max()
- alias()
- format_number()
- orderBy()

#### Business Applications

- Sales Analysis
- KPI Reporting
- Performance Tracking
- Data Summarization

---

### 5. PySpark Join Operations

**File:** `pyspark_join_operations.ipynb`

#### Concepts Covered

- Combining Multiple DataFrames
- Relational Data Processing
- Join Strategies

#### Join Types Covered

- Inner Join
- Left Join
- Right Join
- Outer Join
- Left Semi Join
- Left Anti Join

#### Business Applications

- Employee Analysis
- Department Mapping
- Data Integration

---

## Learning Outcomes

Through these projects, I gained practical experience in:

- Working with Apache Spark
- Performing DataFrame Operations
- Processing Structured Data
- Writing PySpark Transformations
- Applying Aggregations and Joins
- Building Foundations for Big Data Analytics

---

## Repository Structure

```
PySpark-Projects
│
├── pyspark_dataframe_basics.ipynb
├── pyspark_dataframe_transformations.ipynb
├── pyspark_filter_operations.ipynb
├── pyspark_groupby_aggregations.ipynb
├── pyspark_join_operations.ipynb
└── README.md
```

---
