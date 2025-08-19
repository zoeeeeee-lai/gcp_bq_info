# BigQuery Stored Objects: Tables, Views, Stored Procedures, and Materialized Views

## Overview

BigQuery provides several types of stored objects to organize, process, and optimize data access. Understanding when and how to use each type is essential for building efficient data architectures.

## 簡化說明 (Simplified Explanation in Chinese)

### 1. Table (資料表)

**是什麼？**
這是最核心的資料儲存單位，實際存放了您所有的原始資料。你可以把它想像成一個 Excel 工作表，所有資料都實實在在地儲存在裡面。

**特性：**

- **儲存：** 實體儲存資料，因此會產生**儲存費用**。
- **查詢：** 每次查詢都會**掃描資料**，產生**查詢費用**。
- **用途：** 儲存各種原始資料，例如網站日誌、交易紀錄或感測器數據。

---

### 2. View (檢視表)

**是什麼？**
View 是一個「虛擬的資料表」，本身並不儲存任何資料，它只是一個**儲存起來的 SQL 查詢語法**。當你查詢 View 時，BigQuery 會即時執行背後的 SQL 語法，然後回傳結果。

**特性：**

- **儲存：** 不儲存任何資料，所以**沒有儲存費用**。
- **查詢：** 每次查詢都會**重新執行底層的 SQL**，因此會產生**查詢費用**。
- **用途：** 簡化複雜查詢、隱藏底層資料架構，或是為不同使用者提供客製化的資料視圖，讓他們只看到需要的欄位。

---

### 3. Stored Procedure (儲存程序)

**是什麼？**
Stored Procedure 是**一組可重複執行的 SQL 陳述式**，可以包含流程控制（如 `IF`, `LOOP`）和變數。它不是用來儲存資料的，而是用來**封裝複雜的業務邏輯或任務流程**。

**特性：**

- **儲存：** 不儲存資料，因此**沒有儲存費用**。
- **執行：** 執行時會執行其內部所有 SQL，從而產生**查詢費用**。
- **用途：** 執行複雜的資料轉換、批次處理、或自動化一系列報表生成步驟。它是一個「動作」，而非一個「資料」。

---

### 4. Materialized View (具體化檢視)

**是什麼？**
Materialized View 是一個特殊的 View，它會**預先計算並儲存**其查詢的結果。當底層的資料表有更新時，BigQuery 會自動更新這個 Materialized View 的內容。

**特性：**

- **儲存：** 儲存實際的資料，因此會產生**儲存費用**。
- **查詢：** 由於結果已經預先計算好，查詢速度通常比一般 View 快很多，且**成本更低**。
- **用途：** 特別適合用來加速那些**重複性高且複雜的聚合查詢**（如 `SUM`、`COUNT`），能有效提升效能並節省費用。

**簡單比喻：**
- **Table** 是原始資料的「倉庫」
- **View** 是通往這個倉庫的「即時導覽」
- **Materialized View** 是「預先整理好的導覽圖」，能讓你更快找到想要的東西
- **Stored Procedure** 是一個可以自動執行的「工作清單」

---

## Tables

### What are Tables?

Tables are the fundamental storage units in BigQuery that contain structured data organized in rows and columns. They are the primary objects where your actual data resides.

### Types of Tables

#### 1. Native Tables
Standard BigQuery tables that store data in BigQuery's columnar format.

```sql
-- Create a native table
CREATE TABLE `project.dataset.customers` (
  customer_id STRING NOT NULL,
  name STRING,
  email STRING,
  created_date DATE,
  total_purchases DECIMAL(10,2)
)
PARTITION BY created_date
CLUSTER BY customer_id;
```

#### 2. External Tables
Tables that reference data stored outside BigQuery (Cloud Storage, Drive, etc.).

```sql
-- Create an external table
CREATE OR REPLACE EXTERNAL TABLE `project.dataset.external_sales`
OPTIONS (
  format = 'CSV',
  uris = ['gs://my-bucket/sales/*.csv'],
  skip_leading_rows = 1
);
```

#### 3. Temporary Tables
Tables that exist only for the duration of a query session.

```sql
-- Create temporary table
CREATE TEMP TABLE temp_analysis AS
SELECT customer_id, SUM(amount) as total_spent
FROM `project.dataset.transactions`
GROUP BY customer_id;
```

### Table Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Partitioning** | Divide table by date/integer ranges | Time-series data optimization |
| **Clustering** | Sort data by specified columns | Query performance improvement |
| **Table Expiration** | Automatic deletion after specified time | Data lifecycle management |
| **Schema Evolution** | Add/modify columns without recreation | Flexible data structure changes |

### Best Practices for Tables

 **Recommended:**
- Use appropriate data types (avoid STRING for numbers)
- Implement partitioning for large time-series data
- Apply clustering for frequently filtered columns
- Set table expiration for temporary data
- Use descriptive table and column names

L **Avoid:**
- Storing small datasets (< 1GB) in multiple tables
- Over-partitioning (creating too many small partitions)
- Frequent schema changes in production tables

## Views

### What are Views?

Views are virtual tables defined by SQL queries that don't store data themselves but provide a layer of abstraction over underlying tables.

### Types of Views

#### 1. Logical Views
Standard views that execute the underlying query each time they're accessed.

```sql
-- Create a logical view
CREATE VIEW `project.dataset.customer_summary` AS
SELECT 
  c.customer_id,
  c.name,
  c.email,
  COUNT(o.order_id) as total_orders,
  SUM(o.amount) as total_spent,
  MAX(o.order_date) as last_order_date
FROM `project.dataset.customers` c
LEFT JOIN `project.dataset.orders` o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name, c.email;
```

#### 2. Authorized Views
Views that allow data access without granting permissions to underlying tables.

```sql
-- Create authorized view for sensitive data
CREATE VIEW `project.dataset.customer_public_info` AS
SELECT 
  customer_id,
  CONCAT(SUBSTR(name, 1, 1), '***') as masked_name,
  REGEXP_REPLACE(email, r'(.{2}).*(@.*)', r'\1***\2') as masked_email,
  created_date
FROM `project.dataset.customers`;
```

### View Advantages

| Advantage | Description | Benefit |
|-----------|-------------|---------|
| **Data Security** | Control access to sensitive columns | Row/column-level security |
| **Query Simplification** | Abstract complex joins and logic | Improved readability |
| **Consistent Logic** | Centralized business rules | Reduced code duplication |
| **Real-time Data** | Always reflects current table state | Up-to-date information |

### View Limitations

- **Performance Impact**: Query executed each time view is accessed
- **Dependency Management**: Changes to underlying tables may break views
- **No Caching**: Results not cached (unlike materialized views)
- **Complex Queries**: May have performance issues with complex logic

## Stored Procedures

### What are Stored Procedures?

Stored procedures are reusable SQL scripts that can contain multiple statements, control flow logic, and parameters. They enable complex data processing workflows within BigQuery.

### Basic Stored Procedure Structure

```sql
-- Create a simple stored procedure
CREATE OR REPLACE PROCEDURE `project.dataset.update_customer_metrics`()
BEGIN
  -- Update customer total purchases
  UPDATE `project.dataset.customers` c
  SET total_purchases = (
    SELECT COALESCE(SUM(amount), 0)
    FROM `project.dataset.orders` o
    WHERE o.customer_id = c.customer_id
  )
  WHERE TRUE;
  
  -- Log the update
  INSERT INTO `project.dataset.audit_log` (
    process_name,
    execution_time,
    rows_affected
  )
  VALUES (
    'update_customer_metrics',
    CURRENT_TIMESTAMP(),
    @@row_count.last_modified_count
  );
END;
```

### Advanced Stored Procedure Features

#### 1. Parameters and Variables
```sql
CREATE OR REPLACE PROCEDURE `project.dataset.analyze_customer_segment`(
  IN segment_type STRING,
  IN date_range_days INT64,
  OUT total_customers INT64,
  OUT avg_purchase_amount FLOAT64
)
BEGIN
  DECLARE start_date DATE;
  SET start_date = DATE_SUB(CURRENT_DATE(), INTERVAL date_range_days DAY);
  
  -- Calculate metrics based on segment
  IF segment_type = 'premium' THEN
    SELECT COUNT(*), AVG(total_purchases)
    INTO total_customers, avg_purchase_amount
    FROM `project.dataset.customers`
    WHERE total_purchases > 1000
      AND created_date >= start_date;
  ELSE
    SELECT COUNT(*), AVG(total_purchases)
    INTO total_customers, avg_purchase_amount
    FROM `project.dataset.customers`
    WHERE total_purchases <= 1000
      AND created_date >= start_date;
  END IF;
END;
```

#### 2. Control Flow and Error Handling
```sql
CREATE OR REPLACE PROCEDURE `project.dataset.process_daily_sales`(
  IN process_date DATE
)
BEGIN
  DECLARE row_count INT64;
  DECLARE error_message STRING;
  
  BEGIN
    -- Start transaction
    BEGIN TRANSACTION;
    
    -- Process sales data
    CREATE OR REPLACE TABLE `project.dataset.daily_sales_summary` AS
    SELECT 
      process_date as sales_date,
      product_id,
      SUM(quantity) as total_quantity,
      SUM(amount) as total_amount
    FROM `project.dataset.raw_sales`
    WHERE DATE(transaction_timestamp) = process_date
    GROUP BY product_id;
    
    -- Check if any data was processed
    SET row_count = (SELECT COUNT(*) FROM `project.dataset.daily_sales_summary`);
    
    IF row_count = 0 THEN
      RAISE USING MESSAGE = FORMAT('No sales data found for date: %t', process_date);
    END IF;
    
    -- Commit transaction
    COMMIT TRANSACTION;
    
    -- Log success
    INSERT INTO `project.dataset.process_log` (
      process_name,
      process_date,
      status,
      rows_processed
    )
    VALUES (
      'process_daily_sales',
      process_date,
      'SUCCESS',
      row_count
    );
    
  EXCEPTION WHEN ERROR THEN
    -- Rollback on error
    ROLLBACK TRANSACTION;
    
    -- Log error
    SET error_message = @@error.message;
    INSERT INTO `project.dataset.process_log` (
      process_name,
      process_date,
      status,
      error_message
    )
    VALUES (
      'process_daily_sales',
      process_date,
      'ERROR',
      error_message
    );
    
    -- Re-raise the error
    RAISE;
  END;
END;
```

### Stored Procedure Use Cases

| Use Case | Description | Example |
|----------|-------------|---------|
| **ETL Workflows** | Complex data transformation pipelines | Multi-step data processing |
| **Data Validation** | Automated data quality checks | Schema validation, business rule checking |
| **Batch Processing** | Scheduled data maintenance tasks | Daily aggregations, cleanup procedures |
| **Business Logic** | Centralized calculation logic | Customer scoring, pricing algorithms |

## Materialized Views

### What are Materialized Views?

Materialized views are precomputed views that physically store query results and automatically refresh when underlying data changes. They provide the convenience of views with the performance of tables.

### Basic Materialized View

```sql
-- Create a materialized view
CREATE MATERIALIZED VIEW `project.dataset.customer_metrics_mv`
PARTITION BY DATE(last_order_date)
CLUSTER BY customer_segment
AS
SELECT 
  c.customer_id,
  c.name,
  c.customer_segment,
  COUNT(o.order_id) as total_orders,
  SUM(o.amount) as total_spent,
  AVG(o.amount) as avg_order_value,
  MAX(o.order_date) as last_order_date,
  DATE_DIFF(CURRENT_DATE(), MAX(o.order_date), DAY) as days_since_last_order
FROM `project.dataset.customers` c
LEFT JOIN `project.dataset.orders` o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name, c.customer_segment;
```

### Advanced Materialized View Features

#### 1. Incremental Refresh
```sql
-- Materialized view optimized for incremental refresh
CREATE MATERIALIZED VIEW `project.dataset.daily_sales_mv`
PARTITION BY sales_date
CLUSTER BY product_category
AS
SELECT 
  DATE(order_timestamp) as sales_date,
  product_id,
  product_category,
  SUM(quantity) as total_quantity,
  SUM(amount) as total_sales,
  COUNT(DISTINCT customer_id) as unique_customers
FROM `project.dataset.orders`
WHERE DATE(order_timestamp) >= '2024-01-01'
GROUP BY 
  DATE(order_timestamp),
  product_id,
  product_category;
```

#### 2. Materialized View with Complex Logic
```sql
-- Advanced analytics materialized view
CREATE MATERIALIZED VIEW `project.dataset.customer_lifetime_value_mv`
PARTITION BY DATE(first_purchase_date)
CLUSTER BY value_segment
AS
WITH customer_metrics AS (
  SELECT 
    customer_id,
    MIN(order_date) as first_purchase_date,
    MAX(order_date) as last_purchase_date,
    COUNT(order_id) as total_orders,
    SUM(amount) as total_spent,
    AVG(amount) as avg_order_value
  FROM `project.dataset.orders`
  GROUP BY customer_id
),
customer_segments AS (
  SELECT 
    *,
    CASE 
      WHEN total_spent >= 5000 THEN 'High Value'
      WHEN total_spent >= 1000 THEN 'Medium Value'
      ELSE 'Low Value'
    END as value_segment,
    DATE_DIFF(last_purchase_date, first_purchase_date, DAY) as customer_lifespan_days
  FROM customer_metrics
)
SELECT 
  customer_id,
  first_purchase_date,
  last_purchase_date,
  total_orders,
  total_spent,
  avg_order_value,
  value_segment,
  customer_lifespan_days,
  CASE 
    WHEN customer_lifespan_days > 0 
    THEN total_spent / customer_lifespan_days 
    ELSE total_spent 
  END as daily_value
FROM customer_segments;
```

### Materialized View Benefits

| Benefit | Description | Impact |
|---------|-------------|--------|
| **Performance** | Pre-computed results | 10-100x faster queries |
| **Automatic Refresh** | Updates when base tables change | Always current data |
| **Cost Efficiency** | Reduced query processing | Lower compute costs |
| **Optimization** | Can be partitioned and clustered | Additional performance gains |

### Materialized View Limitations

- **Storage Costs**: Physical storage required for results
- **Refresh Latency**: Small delay in data freshness
- **Base Table Restrictions**: Not all operations supported
- **Maintenance Overhead**: Automatic refresh uses compute resources

## Comparison Matrix

| Feature | Table | View | Stored Procedure | Materialized View |
|---------|-------|------|------------------|-------------------|
| **Data Storage** | Physical | Virtual | N/A | Physical |
| **Performance** | Fast | Variable | Fast | Very Fast |
| **Refresh** | Manual | Real-time | Manual | Automatic |
| **Storage Cost** | High | None | Low | Medium |
| **Query Cost** | Low | Variable | Low | Very Low |
| **Complexity** | Low | Medium | High | Medium |
| **Use Case** | Data storage | Data abstraction | Data processing | Performance optimization |

## Decision Framework

### When to Use Tables
- **Primary data storage** needs
- **High-volume transactional** data
- **Raw data ingestion** from external sources
- **Long-term data retention** requirements

### When to Use Views
- **Data security** and access control
- **Query simplification** for complex joins
- **Consistent business logic** across applications
- **Real-time data** requirements with acceptable performance

### When to Use Stored Procedures
- **Complex ETL workflows** with multiple steps
- **Data validation** and quality checks
- **Automated maintenance** tasks
- **Business logic** that requires control flow

### When to Use Materialized Views
- **Frequently queried** complex aggregations
- **Dashboard and reporting** queries
- **Performance-critical** applications
- **Pre-computed analytics** use cases

## Implementation Best Practices

### 1. Security and Access Control
```sql
-- Grant appropriate permissions
GRANT `roles/bigquery.dataViewer` ON TABLE `project.dataset.customers` TO "user:analyst@company.com";
GRANT `roles/bigquery.dataEditor` ON TABLE `project.dataset.staging_data` TO "serviceAccount:etl@project.iam.gserviceaccount.com";
```

### 2. Monitoring and Maintenance
```sql
-- Monitor materialized view refresh status
SELECT 
  table_name,
  last_refresh_time,
  refresh_watermark,
  refresh_count
FROM `project.dataset.INFORMATION_SCHEMA.MATERIALIZED_VIEWS`
WHERE table_name = 'customer_metrics_mv';
```

### 3. Performance Optimization
```sql
-- Optimize with appropriate partitioning and clustering
CREATE MATERIALIZED VIEW `project.dataset.optimized_mv`
PARTITION BY DATE(transaction_date)
CLUSTER BY customer_segment, product_category
OPTIONS (
  enable_refresh = true,
  refresh_interval_minutes = 60
)
AS SELECT ...;
```

## Cost Optimization Strategies

### 1. Choose the Right Object Type
- Use **tables** for raw data storage
- Use **views** for simple transformations
- Use **materialized views** for expensive aggregations
- Use **stored procedures** for complex processing logic

### 2. Optimize Storage and Compute
- Implement **partitioning** and **clustering** appropriately
- Set **table expiration** for temporary data
- Use **authorized views** to limit data access
- Schedule **stored procedure** execution during off-peak hours

### 3. Monitor Usage and Costs
```sql
-- Query to monitor object usage and costs
SELECT 
  table_name,
  table_type,
  SUM(total_logical_bytes) as total_storage_bytes,
  COUNT(*) as query_count
FROM `project.dataset.INFORMATION_SCHEMA.JOBS_BY_PROJECT` j
JOIN `project.dataset.INFORMATION_SCHEMA.TABLES` t ON j.destination_table.table_id = t.table_name
WHERE j.creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY table_name, table_type
ORDER BY total_storage_bytes DESC;
```

## Summary

Understanding the different types of BigQuery stored objects enables you to:

- **Optimize performance** through appropriate object selection
- **Reduce costs** by choosing the most efficient storage and compute patterns
- **Improve maintainability** with proper abstraction layers
- **Enhance security** through controlled data access

Choose the right combination of tables, views, stored procedures, and materialized views based on your specific data architecture needs, query patterns, and performance requirements.