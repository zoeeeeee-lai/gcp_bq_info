# Query Optimization in BigQuery

## Overview

Effective query optimization in BigQuery is essential for reducing costs and improving performance. This guide covers core strategies including selective column retrieval, partition filtering, clustering optimization, efficient JOIN operations, and caching mechanisms. By implementing these techniques, you can significantly reduce data processing costs while maintaining fast query execution times.


## 簡化說明 (Simplified Explanation in Chinese)

- **避免使用 `SELECT *`**：只選取需要的欄位，減少資料處理量
- **在 `WHERE` 子句中加上分割區的篩選條件**：大幅減少掃描的資料量，降低成本
- **善用叢集表格的優勢**：叢集表格可以根據一個或多個欄位對資料進行排序。當你的查詢在 `WHERE` 子句中使用這些叢集欄位時，BigQuery 能夠更有效地排除不相關的資料區塊（blocks），進一步減少讀取的資料量
- **先篩選再 JOIN**：在 `JOIN` 兩個大表之前，先使用 `WHERE` 子句篩選資料，可以大幅減少需要處理的資料量
- **避免重複的子查詢**：如果一個子查詢在多個地方被使用，可以考慮將其結果**具體化（materialize）**成一個暫時性表格，再從這個暫時性表格進行查詢
- **使用具體化檢視（[Materialized Views](stored_object.md)）**：對於經常被執行的重複性或複雜聚合查詢，可以建立一個具體化檢視。這會預先計算結果並快取，當你查詢這個檢視時，BigQuery 會直接使用快取的結果，大大提升效能並降低成本
- **善用快取（Cache）**：BigQuery 會自動快取相同查詢的結果（預設在 24 小時內），當你執行完全一樣的查詢時，它會直接返回快取的結果而不會產生費用
    - **重複執行相同的查詢**：如果你需要多次查看某個查詢的結果，直接重新執行即可
    - **避免不必要的改變**：查詢語法中的任何微小變動（例如註解、欄位順序、空格）都可能導致快取失效。如果不需要變動，請保持查詢語法一致

---

## Core Optimization Strategies

### 1. Selective Column Retrieval
- **Avoid `SELECT *`** - Only select required columns to minimize data processing
- **Benefits:** Reduced I/O, lower costs, improved performance

### 2. Partition Filtering
- **Always include partition filters** in `WHERE` clauses when querying partitioned tables
- **Example:**
  ```sql
  WHERE DATE(created_at) BETWEEN '2024-01-01' AND '2024-01-31'
  ```
- **Impact:** Dramatically reduces scanned data volume

### 3. Clustering Optimization
Clustered tables can efficiently exclude irrelevant data blocks when queries use clustering fields in `WHERE` clauses.

**Performance Benefits:**
- Faster query execution
- Reduced data scanning
- Lower query costs

## Advanced Query Strategies

### 4. Efficient JOIN Operations
- **Filter before JOIN:** Apply `WHERE` conditions before joining large tables
- **Benefits:** Reduces the dataset size processed during joins

**Example:**
```sql
-- Optimized approach
WITH filtered_sales AS (
    SELECT product_id, amount, date
    FROM sales_table
    WHERE date >= '2024-01-01'
),
filtered_products AS (
    SELECT product_id, category
    FROM products_table
    WHERE category = 'Electronics'
)
SELECT f1.*, f2.category
FROM filtered_sales f1
JOIN filtered_products f2 ON f1.product_id = f2.product_id
```

### 5. Subquery Optimization
- **Avoid duplicate subqueries:** Materialize repeated subquery results into temporary tables
- **Use Common Table Expressions (CTEs)** for better readability and performance

## Performance Enhancement Techniques

### 6. Materialized Views
> **📚 Reference:** [Table, View, Stored Procedure, Materialized View](stored_object.md)

- **Use Case:** Frequently executed complex aggregation queries
- **Benefits:**
  - Pre-computed results with caching
  - Significant performance improvement
  - Cost reduction for repeated queries

**Example:**
```sql
CREATE MATERIALIZED VIEW `project.dataset.sales_summary`
PARTITION BY DATE(transaction_date)
CLUSTER BY product_category
AS
SELECT 
    DATE(transaction_date) as transaction_date,
    product_category,
    SUM(amount) as total_sales,
    COUNT(*) as transaction_count
FROM `project.dataset.sales_raw`
GROUP BY 1, 2
```

### 7. Query Result Caching
BigQuery automatically caches identical query results for 24 hours by default.

#### Cache Optimization Tips
- **Reuse identical queries:** Execute the same query to leverage cached results (no additional cost)
- **Maintain query consistency:** Any minor changes invalidate the cache
  - Comments
  - Column order
  - Whitespace differences

#### Cache Best Practices
```sql
-- ✅ Good: Consistent formatting
SELECT product_id, SUM(amount) as total
FROM sales_table
WHERE date >= '2024-01-01'
GROUP BY product_id

-- ❌ Bad: Different formatting breaks cache
SELECT product_id, SUM(amount) AS total  -- Different alias case
FROM sales_table
WHERE date >= '2024-01-01'  -- Extra spaces
GROUP BY product_id
```

## Query Execution Guidelines

### Performance Checklist
- Use specific column selection instead of `SELECT *`
- Include partition filters in `WHERE` clauses
- Leverage clustering fields for filtering
- Apply filters before JOINs
- Consider materialized views for repeated complex queries
- Maintain consistent query formatting for caching
- Monitor query costs and execution time

### Cost Optimization Tips
1. **Preview query costs** using the BigQuery console estimator
2. **Use approximation functions** (`APPROX_COUNT_DISTINCT`) for exploratory analysis
3. **Limit result sets** appropriately for development/testing
4. **Schedule queries** during off-peak hours when possible