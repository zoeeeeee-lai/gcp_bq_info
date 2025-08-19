# Creating Tables in BigQuery

## Overview

BigQuery optimizes query performance through partitioning and clustering strategies. The system first filters data based on partitions, then uses clustering within each partition to further reduce the data blocks scanned. Any changes to partition or clustering keys require table reconstruction.

> **📚 Reference:** [Partitioned Table vs Clustered Table](partitioned_table_vs_clustered_table.md)

## 簡化說明 (Simplified Explanation in Chinese)

**BigQuery 會先根據分割區篩選資料，再在每個分割區內利用叢集來進一步減少掃描的資料區塊，分割區與叢集鍵的任何更改都需要重建表格。**

- **Partitioned by date column from raw data table**
    - **require_partition_filter = TRUE**
- **使用叢集（Clustered Tables）**
    
    叢集鍵的數量會直接影響效能，重點不在於「越多越好」，而在於「適當」。
    
    - **根據常用的篩選條件來設定叢集欄位**：**`CLUSTER BY`**：後面可以指定一個或多個欄位（最多四個）。這些欄位應是您最常在 `WHERE` 子句中用來篩選的欄位。
        - 假設 `daily_sales` 表格**叢集化**在 `product_id` 這個欄位上。這意味著，同一 `product_id` 的資料會被儲存在一起，讓查詢特定商品的效能更好。**表格 `daily_sales` (叢集鍵：`product_id`)**：資料依照 `product_id` 排序。
    - **叢集鍵的順序決定了資料的排序層級**。系統會先按照第一個叢集鍵排序，接著在第一個叢集鍵值相同的情況下，再按照第二個叢集鍵排序，以此類推。
        - 假設你現在的叢集鍵是 `(product_id, customer_id)`：
            - **查詢 `WHERE product_id = 'A'`**：系統會非常有效率地找到所有 `product_id` 為 'A' 的資料，因為這些資料都緊密地儲存在一起。這時，`customer_id` 的排序也能幫助你進一步篩選，但核心優勢來自於 `product_id`。
            - **查詢 `WHERE customer_id = 'B'`**：這時，效能會比較差。因為`customer_id`是第二個排序的欄位，系統會先依據`product_id`分組。`customer_id`為'B'的資料可能分散在每一個`product_id`的區塊中，系統必須掃描很多不同的資料區塊才能找到所有符合條件的資料。
    
    **注意事項！**
    
    - **叢集（Clustered）：** 在 BigQuery 中，叢集是資料物理儲存層級的特性，它會在資料寫入時根據你指定的欄位進行排序。因此，如果你想修改叢集欄位，BigQuery 必須重新讀取所有資料，按照新的叢集欄位排序後，再將資料寫入一個新表格。這就是為什麼需要「重建表格」的原因。
    - **分割區（Partitioned）：** 分割區則相對彈性。當你建立一個分割區表格後，通常可以 **增加新的分割區**（例如，加入新一天的資料），而不需要重建整個表格。然而，如果你想 **修改分割區的欄位**（例如，從按天分割改為按月分割），這就和叢集一樣，需要重建表格，因為這會改變資料的組織方式。

---

## Partitioning Strategy

### Date-based Partitioning
- **Source:** Date column from raw data table
- **Configuration:** `require_partition_filter = TRUE`

## Clustering Implementation

### Key Principles
The number of clustering keys directly impacts performance. The focus should be on "appropriateness" rather than "more is better".

### Clustering Configuration

#### Field Selection
- **Syntax:** `CLUSTER BY` followed by one to four columns
- **Criteria:** Choose columns most frequently used in `WHERE` clauses

#### Example: Product Sales Table
```sql
CREATE TABLE `project.dataset.daily_sales`
PARTITION BY DATE(transaction_date)
CLUSTER BY product_id
AS SELECT ...
```

With `product_id` as the clustering key, data with the same `product_id` is stored together, optimizing queries for specific products.

### Clustering Key Order

The order of clustering keys determines the sorting hierarchy. The system sorts by the first key, then by the second key within equal first key values, and so on.

#### Performance Impact Example
**Clustering keys:** `(product_id, customer_id)`

| Query Type | Performance | Explanation |
|------------|-------------|-------------|
| `WHERE product_id = 'A'` | **Excellent** | Data for product 'A' is stored contiguously |
| `WHERE customer_id = 'B'` | **Poor** | Customer 'B' data is scattered across product groups |

**Best Practice:** Place the most selective and frequently queried columns first.

## Important Considerations

### Clustering Modifications
- **Storage Level Impact:** Clustering affects physical data storage and sorting during write operations
- **Modification Requirement:** Changing clustering fields requires table reconstruction
- **Process:** BigQuery must re-read all data, sort by new clustering fields, and write to a new table

### Partitioning Flexibility
- **Adding Partitions:** New partitions (e.g., daily data) can be added without rebuilding
- **Modifying Partition Fields:** Changing partition strategy (e.g., daily to monthly) requires table reconstruction

![Clustered vs Partitioned Tables](image.png)

## Cost and Permission Considerations

### Reconstruction Costs
- **Query Fees:** One-time cost for scanning all data from the original table
- **Processing Time:** Proportional to table size and complexity

### Required Permissions
- `bigquery.tables.create`
- `bigquery.tables.delete`
- `bigquery.tables.update`
- Appropriate dataset-level permissions