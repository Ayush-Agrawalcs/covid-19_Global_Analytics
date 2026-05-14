# COVID-19 Big Data Analytics using Apache Spark

## 📌 Project Overview

This project demonstrates end-to-end Big Data processing using Apache Spark. The dataset contains COVID-19 statistics from multiple sources. The project covers ingestion, cleaning, transformation, analytics, optimization, and execution plan analysis using Spark SQL, DataFrame API, and RDD API.

The implementation follows a layered architecture:

* Raw Layer (CSV files in HDFS)
* Staging Layer (Cleaned Parquet files)
* Analytics Layer (Processed insights stored in Parquet)

---

# 🏗️ Architecture

Raw CSV → Data Cleaning → Parquet (Staging) → Analytics → Optimized Queries → Execution Plan Analysis

---

# 📂 Dataset Files Used

1. full_grouped.csv
2. day_wise.csv
3. country_wise_latest.csv
4. worldometer_data.csv
5. usa_county_wise.csv
6. covid_19_clean_complete.csv

All datasets are stored in HDFS:

hdfs://localhost:9000/data/covid/

---

# ⚙️ Technologies Used

* Apache Spark (DataFrame, SQL, RDD)
* HDFS
* PySpark
* Parquet File Format
* Window Functions
* Spark SQL

---

# 📌 Tasks Implemented

## Task 1–3: Data Ingestion & Cleaning

* Defined custom schemas
* Converted Date columns to proper format
* Replaced null values
* Standardized column names
* Stored cleaned data in Parquet format

---

## Task 4: Infection Rate Analysis

* Confirmed cases per 1000 population
* Active cases per 1000 population
* Top 10 countries by infection rate
* WHO region infection ranking

---

## Task 5: Recovery Efficiency

* Recovery percentage per country
* 7-day rolling recovery average (Window Function)
* Country with fastest recovery growth
* Peak recovery day per country

---

## Task 6: Global Trend Analysis

* Global daily average new cases
* Spike detection using Z-score
* Peak global death date
* Month-over-Month death growth rate

---

## Task 7: USA Drilldown Analysis

* Aggregated county to state level
* Top 10 affected states
* Data skew detection
* Impact of skew in distributed systems

---

## Task 8: RDD-Based Implementation

* Total confirmed per country (reduceByKey)
* Total deaths per country
* Death percentage using RDD
* Comparison between RDD and DataFrame performance

---

## Task 9: Spark SQL Implementation

* Created temporary views
* SQL-based analytics queries
* Rolling averages using SQL window functions
* Compared SQL physical plan with DataFrame API

---

## Task 10: Performance Optimization

### Partition Strategy

* Repartition by Date
* Repartition by Country
* Used repartition() and coalesce()

### Data Skew Handling

* Identified skewed countries (e.g., USA)
* Implemented salting technique
* Optimized skew join

### Broadcast Join

* Used broadcast join for worldometer_data
* Verified using explain("formatted")

### Shuffle Optimization

* Tuned spark.sql.shuffle.partitions
* Reduced unnecessary wide transformations
* Combined filters before joins

### Caching Strategy

* Used cache()
* Used persist(StorageLevel.MEMORY_AND_DISK)
* Explained when caching degrades performance

---

## Task 11: Execution Plan Analysis

Used:

* df.explain("extended")

Identified:

* Exchange (Shuffle operation)
* BroadcastHashJoin
* SortMergeJoin
* WholeStageCodegen

---

# 📊 Key Concepts Demonstrated

* Narrow vs Wide Transformations
* Shuffle Mechanics
* Partitioning Strategy
* Broadcast Optimization
* Window Functions
* ReduceByKey vs GroupByKey
* Physical Execution Plans

---

# 🚀 How to Run

1. Start Hadoop and Spark
2. Upload raw CSV files to HDFS
3. Run ingestion script
4. Run analytics tasks
5. Use spark-submit for execution plan analysis

Example:

spark-submit Task11_ExecutionPlan.py

---

# 📈 Why Parquet?

* Columnar storage
* Compression
* Predicate pushdown
* Faster aggregations
* Better performance than CSV

---

# 📌 Conclusion

This project demonstrates practical implementation of Big Data processing using Spark. It covers ingestion, transformation, analytics, optimization, and execution plan interpretation, making it suitable for academic evaluation and industry-level understanding.

---

# 👨‍💻 Author

Ayush Agrawal

Big Data & Spark Project
