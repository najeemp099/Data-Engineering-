**PySpark Incremental Data Loading with Delta Lake**

A hands-on implementation of data deduplication and incremental UPSERT operations using PySpark, Delta Lake, and Databricks.

This project demonstrates how to process incoming product records, identify duplicate entries, retain the latest version of each record, and synchronize changes with a target Delta table using conditional MERGE operations.

The implementation follows a common incremental data processing pattern used in modern Data Engineering pipelines.

**Technologies Used**
- Python
- PySpark
- Databricks
- Delta Lake
- Spark SQL

**Implementation**

Step 1: **Data Ingestion**
Read source product records into a Spark DataFrame.

Step 2: **Data Deduplication**
Use row_number() with Window Functions to retain the latest record for each product ID.

Step 3: **Delta Table Initialization**
Check whether the target Delta table exists. Create it if necessary.

Step 4: **Incremental UPSERT**
Use Delta Lake MERGE to update existing records and insert new records.
Business Logic
Condition	Action
ID exists and source is newer	Update
ID exists and source is older	Keep existing
ID does not exist	Insert

**1.Data Ingestion**
<img width="1000" height="508" alt="image" src="https://github.com/user-attachments/assets/b28c7f72-910e-4b63-ba8a-605d00deaa95" />

**2.Data Deduplication Using Window Functions**
<img width="1000" height="508" alt="image" src="https://github.com/user-attachments/assets/becd4def-8105-434a-9326-57a2110537ff" />

**3.Incremental UPSERT Using Delta Lake MERGE**
<img width="1000" height="508" alt="image" src="https://github.com/user-attachments/assets/f58eeb4c-8c19-4879-9b70-67c06b4916ea" />

**4.Final Execution and Output**
<img width="1000" height="508" alt="image" src="https://github.com/user-attachments/assets/979e74e5-aae3-432d-b98d-d79809d7843c" />

**Key Learnings**
- Window Functions
- Data Deduplication
- Incremental Data Loading
- Delta Lake MERGE
- Conditional UPSERT
- Delta Table Management

The current implementation provides a foundation for incremental data processing. The following improvements can further strengthen its reliability and scalability:

**Data Quality Checks:** Validate null business keys, timestamps, and invalid records before processing.

**Deterministic Deduplication:** Introduce additional tie-breaker columns when multiple records have identical timestamps.

**Schema Validation**: Handle unexpected schema changes between source and target datasets.

**MERGE Metrics:** Capture inserted, updated, and unchanged record counts.

**Error Handling:** Implement specific exception handling and safe recovery mechanisms.

**Idempotency Testing:** Validate that repeated processing of the same source data produces consistent target results.

**Performance Optimization:** Evaluate file sizes, partitioning strategies, and Delta Lake OPTIMIZE operations as data volume increases.

**Conclusion :**
This Concept demonstrates a practical approach to incremental data loading using PySpark and Delta Lake.

By combining Window Functions for deduplication with conditional MERGE operations, the implementation provides a structured approach to maintaining the latest eligible records in a Delta table without requiring a complete data reload for every incoming batch.

The Concept serves as a foundation for exploring more advanced Data Engineering concepts, including scalable ETL pipelines, data quality management, and reliable incremental processing.

**Author:** Najeem Pathan

**Focus Areas:** Data Engineering | Apache Spark | PySpark | Databricks | Delta Lake

