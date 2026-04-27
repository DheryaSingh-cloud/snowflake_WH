# 📘 End-to-End Data Engineering Project (Snowflake + DBT + S3 + Snowpipe)

---

# 📌 Project Overview

This project demonstrates a **production-grade data engineering pipeline** with real, implementable examples. Every step includes actual SQL/DBT logic so that even a beginner can follow and build it.

We simulate an **e-commerce orders pipeline**, where raw JSON files arrive in S3 and are transformed into analytical tables.

---

# 🧱 Step 1: S3 Data Source Setup (WITH EXAMPLE)

We assume incoming order data like:

```json
{
  "order_id": 101,
  "customer_id": 1001,
  "product_id": 501,
  "amount": 250.75,
  "order_date": "2024-01-01"
}
```

Upload into:

```
s3://ecom-bucket/raw/orders/year=2024/month=01/day=01/orders_1.json
```

👉 WHY:
- Partitioning improves ingestion performance
- JSON allows flexible schema
- Real systems always store raw immutable data

---

# ❄️ Step 2: Snowflake Setup (WITH EXAMPLE)

```sql
CREATE WAREHOUSE compute_wh
WAREHOUSE_SIZE='SMALL'
AUTO_SUSPEND=60;

CREATE DATABASE ecom_db;

CREATE SCHEMA raw;
CREATE SCHEMA staging;
CREATE SCHEMA intermediate;
CREATE SCHEMA mart;
```

👉 WHY:
- Separate schemas = clean architecture
- Warehouse handles compute independently

---

# 📥 Step 3: Snowpipe (REAL EXAMPLE)

```sql
CREATE STAGE orders_stage
URL='s3://ecom-bucket/raw/orders/'
FILE_FORMAT=(TYPE=JSON);

CREATE TABLE raw.orders_raw (
  data VARIANT
);

CREATE PIPE orders_pipe
AUTO_INGEST=TRUE
AS
COPY INTO raw.orders_raw
FROM @orders_stage;
```

👉 WHAT HAPPENS:
- File lands in S3
- Snowpipe auto loads into `orders_raw`
- JSON stored in VARIANT column

---

# 📦 Step 4: COPY INTO (BACKFILL EXAMPLE)

```sql
COPY INTO raw.orders_raw
FROM @orders_stage
FILE_FORMAT=(TYPE=JSON);
```

👉 USE CASE:
- Historical load
- Reprocessing failed files

---

# 🧪 Step 5: Staging Layer (DBT EXAMPLE)

```sql
-- models/staging/stg_orders.sql

SELECT
  data:order_id::INT AS order_id,
  data:customer_id::INT AS customer_id,
  data:product_id::INT AS product_id,
  data:amount::FLOAT AS amount,
  TO_DATE(data:order_date::STRING) AS order_date
FROM raw.orders_raw;
```

👉 OUTPUT:

| order_id | customer_id | amount | order_date |
|----------|------------|--------|------------|
| 101      | 1001       | 250.75 | 2024-01-01 |

👉 WHY:
- Convert semi-structured → structured
- No business logic yet

---

# 🔄 Step 6: Intermediate Layer (BUSINESS LOGIC EXAMPLE)

```sql
-- models/intermediate/int_orders.sql

SELECT
  order_id,
  customer_id,
  product_id,
  amount,
  order_date,
  CASE 
    WHEN amount > 200 THEN 'HIGH_VALUE'
    ELSE 'LOW_VALUE'
  END AS order_category
FROM {{ ref('stg_orders') }};
```

👉 OUTPUT:

| order_id | amount | order_category |
|----------|--------|---------------|
| 101      | 250.75 | HIGH_VALUE    |

👉 WHY:
- Apply business logic once
- Reusable across models

---

# 📊 Step 7: Mart Layer (FACT + DIM EXAMPLE)

### FACT TABLE

```sql
-- models/mart/fact_orders.sql

SELECT
  order_id,
  customer_id,
  product_id,
  amount,
  order_date
FROM {{ ref('int_orders') }};
```

### DIM TABLE

```sql
-- models/mart/dim_customers.sql

SELECT DISTINCT
  customer_id
FROM {{ ref('stg_orders') }};
```

👉 STAR SCHEMA:

Fact → Orders  
Dim → Customers  

👉 WHY:
- Optimized for BI tools
- Simple joins

---

# ⚡ Step 8: Optimization (REAL EXAMPLES)

### Clustering

```sql
ALTER TABLE mart.fact_orders CLUSTER BY (order_date);
```

👉 WHY:
- Faster filtering on date

---

### Query Optimization Example

BAD:
```sql
SELECT * FROM fact_orders;
```

GOOD:
```sql
SELECT order_id, amount
FROM fact_orders
WHERE order_date = '2024-01-01';
```

👉 WHY:
- Reduce scan cost

---

# 📡 Step 9: Monitoring (REAL QUERIES)

```sql
SELECT query_text, execution_time
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
ORDER BY execution_time DESC;
```

```sql
SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.PIPE_USAGE_HISTORY;
```

👉 WHY:
- Identify slow queries
- Track ingestion issues

---

# ⏱️ Step 10: SLA + TASK EXAMPLE

```sql
CREATE TASK daily_orders_task
WAREHOUSE=compute_wh
SCHEDULE='1 DAY'
AS
INSERT INTO mart.fact_orders
SELECT * FROM intermediate.int_orders;
```

👉 WHY:
- Automate pipeline
- Ensure daily refresh

---

# 🔐 Step 11: Data Governance (REAL EXAMPLE)

### Role Creation

```sql
CREATE ROLE analyst_role;

GRANT SELECT ON ALL TABLES IN SCHEMA mart TO ROLE analyst_role;
```

### Masking Policy

```sql
CREATE MASKING POLICY mask_customer_id AS (val STRING) 
RETURNS STRING ->
CASE 
  WHEN CURRENT_ROLE() IN ('ADMIN') THEN val
  ELSE 'XXXX'
END;
```

👉 WHY:
- Secure sensitive data
- Control access

---

# 🧪 Step 12: DBT Testing (CRITICAL)

```yaml
models:
  - name: stg_orders
    columns:
      - name: order_id
        tests:
          - not_null
          - unique
```

👉 WHY:
- Prevent bad data
- Ensure pipeline reliability

---

# 🚀 FINAL RESULT

You now have:

- Real-time ingestion (Snowpipe)
- Batch ingestion (COPY)
- Clean layered architecture
- DBT transformations
- Fact + dimension modeling
- Monitoring + SLA + Governance

This is **exactly how Tier-1 companies design pipelines**.

