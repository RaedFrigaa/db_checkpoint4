# Practical DLoader Implementation Guide

## Table of Contents

1. [DLoader Configuration Examples](#dloader-configuration-examples)
2. [SQL Query Examples](#sql-query-examples)
3. [MongoDB Implementation](#mongodb-implementation)
4. [Transformation Scripts](#transformation-scripts)
5. [Validation Queries](#validation-queries)
6. [Monitoring and Troubleshooting](#monitoring-and-troubleshooting)

---

## DLoader Configuration Examples

### Basic Configuration

```yaml
dloader:
  version: "2.0"

  source:
    type: "mysql"
    connection:
      host: "localhost"
      port: 3306
      username: "root"
      password: "password"
      database: "source_db"
      charset: "utf8mb4"

    options:
      pool_size: 10
      connection_timeout: 30
      query_timeout: 300

  target:
    type: "mongodb"
    connection:
      uri: "mongodb://localhost:27017"
      database: "target_db"
      username: "admin"
      password: "password"
      authentication_source: "admin"

    options:
      write_batch_size: 1000
      max_pool_size: 10
      min_pool_size: 5

  migration:
    batch_size: 5000
    parallel_threads: 4
    retry_strategy:
      max_retries: 3
      backoff_multiplier: 2
      initial_delay_ms: 1000

    logging:
      level: "INFO"
      output_file: "/var/log/dloader.log"
      include_query_logs: false
```

### Advanced Configuration with Transformations

```yaml
dloader:
  version: "2.0"

  migrations:
    - name: "users_migration"
      source_tables: ["users"]
      target_collection: "users"

      field_mapping:
        user_id: "_id"
        first_name: "first_name"
        last_name: "last_name"
        email: "email"
        created_at: "created_at"
        updated_at: "updated_at"

      transformations:
        email:
          type: "lowercase"
        created_at:
          type: "date_conversion"
          format: "ISO8601"
        user_id:
          type: "cast"
          target_type: "ObjectId"

      filters:
        active: true
        - created_at: { "$gte": "2020-01-01" }

      indexes:
        - field: "email"
          unique: true
        - field: "created_at"
          direction: "descending"
        - fields:
            email: 1
            created_at: -1
          name: "email_date_index"

    - name: "orders_migration"
      source_tables: ["orders", "order_items", "shipments"]
      target_collection: "orders"

      denormalization:
        embed:
          - source_table: "order_items"
            target_field: "items"
            join_key: "order_id"
          - source_table: "shipments"
            target_field: "shipment"
            join_key: "order_id"
            single: true

      aggregations:
        - field: "total_amount"
          expression: "SUM(items.quantity * items.price)"
          target_field: "calculated_total"
        - field: "item_count"
          expression: "COUNT(items)"
          target_field: "total_items"

      field_mapping:
        order_id: "_id"
        customer_id: "customer_id"
        order_date: "order_date"
        status: "status"

      transformations:
        order_date:
          type: "date_conversion"
          format: "UNIX_TIMESTAMP"
        status:
          type: "enum_mapping"
          values:
            "1": "pending"
            "2": "processing"
            "3": "shipped"
            "4": "delivered"

      indexes:
        - field: "customer_id"
        - field: "order_date"
        - fields:
            customer_id: 1
            order_date: -1

    - name: "customer_reviews_migration"
      source_tables: ["products", "reviews"]
      target_collection: "products"

      denormalization:
        embed:
          - source_table: "reviews"
            target_field: "reviews"
            join_key: "product_id"
            filter: "rating > 0"

      field_mapping:
        product_id: "_id"
        product_name: "name"
        category: "category"
        price: "price"

      transformations:
        price:
          type: "cast"
          target_type: "decimal"

      sorting:
        collection: "reviews"
        field: "created_at"
        direction: "descending"
        limit: 100

  validation:
    enabled: true

    pre_migration:
      row_count: true
      null_values: true
      unique_constraints: true
      data_types: true
      custom_rules:
        - query: "SELECT COUNT(*) FROM orders WHERE total_amount < 0"
          expected_count: 0
          description: "No negative order amounts"

    post_migration:
      row_count: true
      sample_verification:
        enabled: true
        sample_size: 1000
        strategies: ["random", "first", "last"]
      aggregation_verification:
        enabled: true
        checks:
          - aggregation: "COUNT(*)"
            source_table: "orders"
            target_field: "total_orders"
      checksum:
        enabled: true
        algorithm: "MD5"
        batch_size: 10000
      deduplication:
        enabled: true
        key_fields: ["email"]
        action: "flag"

  recovery:
    checkpoint_enabled: true
    checkpoint_interval: 50000
    checkpoint_directory: "/var/dloader/checkpoints"

    error_handling:
      strategy: "retry_then_skip"
      skip_error_log: "/var/log/dloader_errors.log"
      max_skip_percentage: 0.1
```

---

## SQL Query Examples

### Example 1: Source Data Structure Analysis

```sql
-- Examine table structure
DESCRIBE users;
DESCRIBE orders;
DESCRIBE order_items;

-- Check data volume
SELECT
    'users' as table_name,
    COUNT(*) as record_count
FROM users
UNION ALL
SELECT
    'orders' as table_name,
    COUNT(*) as record_count
FROM orders
UNION ALL
SELECT
    'order_items' as table_name,
    COUNT(*) as record_count
FROM order_items;

-- Identify NULL values
SELECT
    'users' as table_name,
    SUM(CASE WHEN user_id IS NULL THEN 1 ELSE 0 END) as null_count
FROM users
UNION ALL
SELECT
    'orders' as table_name,
    SUM(CASE WHEN order_id IS NULL THEN 1 ELSE 0 END) as null_count
FROM orders;

-- Check for duplicates
SELECT email, COUNT(*) as count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Data type verification
SELECT
    COLUMN_NAME,
    DATA_TYPE,
    CHARACTER_MAXIMUM_LENGTH,
    IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'users'
ORDER BY ORDINAL_POSITION;
```

### Example 2: Complex Data Aggregation for Denormalization

```sql
-- Prepare data for embedding orders within customers
SELECT
    u.user_id,
    u.name,
    u.email,
    u.created_at,
    JSON_ARRAYAGG(
        JSON_OBJECT(
            'order_id', o.order_id,
            'order_date', o.order_date,
            'total', o.total,
            'status', o.status,
            'items', (
                SELECT JSON_ARRAYAGG(
                    JSON_OBJECT(
                        'product_name', oi.product_name,
                        'quantity', oi.quantity,
                        'price', oi.price,
                        'subtotal', oi.quantity * oi.price
                    )
                )
                FROM order_items oi
                WHERE oi.order_id = o.order_id
            )
        )
    ) as orders
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
GROUP BY u.user_id, u.name, u.email, u.created_at;

-- Extract and calculate aggregates
SELECT
    u.user_id,
    COUNT(o.order_id) as total_orders,
    SUM(o.total) as lifetime_value,
    AVG(o.total) as avg_order_value,
    MAX(o.order_date) as last_order_date,
    MIN(o.order_date) as first_order_date
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
GROUP BY u.user_id;
```

### Example 3: Data Quality Checks

```sql
-- Check for referential integrity violations
SELECT COUNT(*) as orphaned_orders
FROM orders o
WHERE NOT EXISTS (
    SELECT 1 FROM users u WHERE u.user_id = o.user_id
);

-- Identify invalid data
SELECT
    order_id,
    total,
    (SELECT SUM(quantity * price) FROM order_items WHERE order_id = orders.order_id) as calculated_total
FROM orders
WHERE total <> (SELECT COALESCE(SUM(quantity * price), 0) FROM order_items WHERE order_id = orders.order_id);

-- Check for data anomalies
SELECT
    'negative_prices' as anomaly_type,
    COUNT(*) as count
FROM order_items
WHERE price < 0
UNION ALL
SELECT
    'future_dates' as anomaly_type,
    COUNT(*) as count
FROM orders
WHERE order_date > NOW();
```

---

## MongoDB Implementation

### Example 1: Creating Collections with Schema Validation

```javascript
// Create users collection with schema validation
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["user_id", "email", "name", "created_at"],
      properties: {
        _id: { bsonType: "objectId" },
        user_id: {
          bsonType: "int",
          description: "Unique user identifier",
        },
        name: {
          bsonType: "string",
          pattern: "^[a-zA-Z ]+$",
        },
        email: {
          bsonType: "string",
          pattern: "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$",
        },
        created_at: { bsonType: "date" },
        updated_at: { bsonType: "date" },
        status: {
          enum: ["active", "inactive", "suspended"],
        },
      },
    },
  },
});

// Create orders collection with denormalized structure
db.createCollection("orders", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["order_id", "customer_id", "order_date", "items"],
      properties: {
        _id: { bsonType: "objectId" },
        order_id: { bsonType: "int" },
        customer_id: { bsonType: "int" },
        order_date: { bsonType: "date" },
        status: {
          enum: ["pending", "processing", "shipped", "delivered", "cancelled"],
        },
        total: { bsonType: "decimal" },
        items: {
          bsonType: "array",
          items: {
            bsonType: "object",
            required: ["product_id", "quantity", "price"],
            properties: {
              product_id: { bsonType: "int" },
              product_name: { bsonType: "string" },
              quantity: { bsonType: "int" },
              price: { bsonType: "decimal" },
              subtotal: { bsonType: "decimal" },
            },
          },
        },
        shipment: {
          bsonType: "object",
          properties: {
            shipment_id: { bsonType: "int" },
            carrier: { bsonType: "string" },
            tracking_number: { bsonType: "string" },
            shipped_date: { bsonType: "date" },
            estimated_delivery: { bsonType: "date" },
          },
        },
        created_at: { bsonType: "date" },
        updated_at: { bsonType: "date" },
      },
    },
  },
});
```

### Example 2: Creating Indexes for Performance

```javascript
// Users collection indexes
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ created_at: -1 });
db.users.createIndex({ status: 1 });
db.users.createIndex({ email: 1, created_at: -1 });

// Orders collection indexes
db.orders.createIndex({ customer_id: 1 });
db.orders.createIndex({ order_date: -1 });
db.orders.createIndex({ status: 1 });
db.orders.createIndex({ customer_id: 1, order_date: -1 });
db.orders.createIndex({ "items.product_id": 1 });

// Text search index for product search
db.products.createIndex({ name: "text", description: "text" });

// TTL index for automatic deletion of old reviews
db.reviews.createIndex({ createdAt: 1 }, { expireAfterSeconds: 15552000 }); // 6 months
```

### Example 3: Sample Denormalized Documents

```javascript
// Users collection with embedded orders
db.users.insertOne({
  _id: ObjectId("507f1f77bcf86cd799439011"),
  user_id: 1,
  name: "John Doe",
  email: "john.doe@example.com",
  created_at: ISODate("2020-01-15T10:30:00Z"),
  updated_at: ISODate("2024-01-15T10:30:00Z"),
  status: "active",
  statistics: {
    total_orders: 15,
    lifetime_value: 2500.5,
    avg_order_value: 166.7,
    last_order_date: ISODate("2024-01-10T15:45:00Z"),
  },
  shipping_address: {
    street: "123 Main St",
    city: "New York",
    state: "NY",
    zip: "10001",
    country: "USA",
  },
  orders: [
    {
      order_id: 101,
      order_date: ISODate("2024-01-10T15:45:00Z"),
      total: 250.0,
      status: "delivered",
      items: [
        {
          product_id: 1,
          product_name: "Laptop",
          quantity: 1,
          price: 999.99,
          subtotal: 999.99,
        },
        {
          product_id: 2,
          product_name: "Mouse",
          quantity: 2,
          price: 25.0,
          subtotal: 50.0,
        },
      ],
      shipment: {
        shipment_id: 1001,
        carrier: "FedEx",
        tracking_number: "794698396398",
        shipped_date: ISODate("2024-01-11T08:00:00Z"),
        estimated_delivery: ISODate("2024-01-13T18:00:00Z"),
      },
    },
  ],
});
```

---

## Transformation Scripts

### Python Transformation Example

```python
import json
from datetime import datetime
from pymongo import MongoClient
import mysql.connector

class DLoaderTransformer:
    def __init__(self, mysql_config, mongo_uri):
        self.mysql_conn = mysql.connector.connect(**mysql_config)
        self.mongo_client = MongoClient(mongo_uri)
        self.mysql_cursor = self.mysql_conn.cursor(dictionary=True)
        self.mongo_db = self.mongo_client['target_db']

    def transform_user(self, sql_user):
        """Transform SQL user row to MongoDB document"""
        return {
            'user_id': sql_user['user_id'],
            'name': sql_user['name'].strip(),
            'email': sql_user['email'].lower(),
            'created_at': sql_user['created_at'],
            'updated_at': sql_user['updated_at'],
            'status': 'active' if sql_user['active'] else 'inactive',
            'metadata': {
                'source': 'migration',
                'migrated_at': datetime.utcnow()
            }
        }

    def transform_orders(self, user_id):
        """Fetch and denormalize orders for a user"""
        query = """
            SELECT o.order_id, o.order_date, o.total, o.status
            FROM orders o
            WHERE o.user_id = %s
            ORDER BY o.order_date DESC
        """
        self.mysql_cursor.execute(query, (user_id,))
        orders = self.mysql_cursor.fetchall()

        denormalized_orders = []
        for order in orders:
            order_doc = {
                'order_id': order['order_id'],
                'order_date': order['order_date'],
                'total': float(order['total']),
                'status': self._map_status(order['status']),
                'items': self._get_order_items(order['order_id']),
                'shipment': self._get_shipment(order['order_id'])
            }
            denormalized_orders.append(order_doc)

        return denormalized_orders

    def _map_status(self, status):
        """Map SQL status codes to MongoDB status strings"""
        status_map = {
            1: 'pending',
            2: 'processing',
            3: 'shipped',
            4: 'delivered',
            5: 'cancelled'
        }
        return status_map.get(status, 'unknown')

    def _get_order_items(self, order_id):
        """Fetch and transform order items"""
        query = """
            SELECT oi.product_id, oi.product_name, oi.quantity, oi.price
            FROM order_items oi
            WHERE oi.order_id = %s
        """
        self.mysql_cursor.execute(query, (order_id,))
        items = self.mysql_cursor.fetchall()

        return [
            {
                'product_id': item['product_id'],
                'product_name': item['product_name'],
                'quantity': item['quantity'],
                'price': float(item['price']),
                'subtotal': float(item['quantity'] * item['price'])
            }
            for item in items
        ]

    def _get_shipment(self, order_id):
        """Fetch shipment details"""
        query = """
            SELECT s.shipment_id, s.carrier, s.tracking_number,
                   s.shipped_date, s.estimated_delivery
            FROM shipments s
            WHERE s.order_id = %s
            LIMIT 1
        """
        self.mysql_cursor.execute(query, (order_id,))
        shipment = self.mysql_cursor.fetchone()

        if shipment:
            return {
                'shipment_id': shipment['shipment_id'],
                'carrier': shipment['carrier'],
                'tracking_number': shipment['tracking_number'],
                'shipped_date': shipment['shipped_date'],
                'estimated_delivery': shipment['estimated_delivery']
            }
        return None

    def migrate_users_batch(self, batch_size=1000):
        """Migrate users and their denormalized orders in batches"""
        query = "SELECT * FROM users LIMIT %s OFFSET %s"
        offset = 0

        while True:
            self.mysql_cursor.execute(query, (batch_size, offset))
            users = self.mysql_cursor.fetchall()

            if not users:
                break

            documents = []
            for user in users:
                user_doc = self.transform_user(user)
                user_doc['orders'] = self.transform_orders(user['user_id'])
                documents.append(user_doc)

            # Bulk insert
            if documents:
                self.mongo_db.users.insert_many(documents)
                print(f"Inserted {len(documents)} user documents")

            offset += batch_size

    def validate_migration(self):
        """Validate the migration"""
        self.mysql_cursor.execute("SELECT COUNT(*) as count FROM users")
        sql_count = self.mysql_cursor.fetchone()['count']

        mongo_count = self.mongo_db.users.count_documents({})

        print(f"SQL Count: {sql_count}")
        print(f"MongoDB Count: {mongo_count}")
        print(f"Match: {sql_count == mongo_count}")

    def close(self):
        self.mysql_cursor.close()
        self.mysql_conn.close()
        self.mongo_client.close()

# Usage
if __name__ == "__main__":
    mysql_config = {
        'host': 'localhost',
        'user': 'root',
        'password': 'password',
        'database': 'source_db'
    }

    mongo_uri = 'mongodb://localhost:27017'

    transformer = DLoaderTransformer(mysql_config, mongo_uri)
    transformer.migrate_users_batch(batch_size=5000)
    transformer.validate_migration()
    transformer.close()
```

---

## Validation Queries

### Pre-Migration Validation

```sql
-- 1. Check source data integrity
SELECT 'Total Records' as check_type, COUNT(*) as value
FROM users
UNION ALL
SELECT 'NULL Emails', COUNT(*)
FROM users WHERE email IS NULL
UNION ALL
SELECT 'Duplicate Emails', COUNT(*)
FROM (SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1) t
UNION ALL
SELECT 'Invalid Data', COUNT(*)
FROM orders WHERE total < 0 OR order_date > NOW();

-- 2. Check referential integrity
SELECT 'Orphaned Orders' as issue, COUNT(*) as count
FROM orders o
WHERE NOT EXISTS (SELECT 1 FROM users u WHERE u.user_id = o.user_id);

-- 3. Analyze data distribution
SELECT
    'Total Orders' as metric,
    COUNT(*) as value
FROM orders
UNION ALL
SELECT
    'Total Order Items',
    COUNT(*)
FROM order_items
UNION ALL
SELECT
    'Average Items per Order',
    ROUND(AVG(item_count), 2)
FROM (SELECT order_id, COUNT(*) as item_count FROM order_items GROUP BY order_id) t;
```

### Post-Migration Validation in MongoDB

```javascript
// 1. Count verification
db.users.countDocuments({}).then((count) => {
  console.log("Users in MongoDB:", count);
});

// 2. Field presence verification
db.users
  .find({
    $or: [
      { email: null },
      { email: { $exists: false } },
      { user_id: null },
      { user_id: { $exists: false } },
    ],
  })
  .count();

// 3. Data integrity checks
db.orders
  .aggregate([
    {
      $addFields: {
        items_total: {
          $sum: "$items.subtotal",
        },
      },
    },
    {
      $match: {
        $expr: { $ne: ["$total", "$items_total"] },
      },
    },
    {
      $project: {
        order_id: 1,
        total: 1,
        calculated_total: "$items_total",
      },
    },
  ])
  .toArray();

// 4. Sample verification (random 100 documents)
db.users
  .aggregate([
    { $sample: { size: 100 } },
    {
      $project: {
        _id: 1,
        user_id: 1,
        email: 1,
        name: 1,
        order_count: { $size: { $ifNull: ["$orders", []] } },
      },
    },
  ])
  .toArray();

// 5. Aggregation verification
db.users
  .aggregate([
    {
      $group: {
        _id: null,
        total_users: { $sum: 1 },
        total_orders: { $sum: { $size: { $ifNull: ["$orders", []] } } },
        avg_orders_per_user: {
          $avg: { $size: { $ifNull: ["$orders", []] } },
        },
      },
    },
  ])
  .toArray();
```

---

## Monitoring and Troubleshooting

### DLoader Monitoring Dashboard Queries

```sql
-- Monitor migration progress
SELECT
    batch_number,
    record_count,
    status,
    duration_seconds,
    records_per_second,
    error_count
FROM migration_batches
ORDER BY batch_number DESC
LIMIT 20;

-- Check error rates
SELECT
    error_type,
    COUNT(*) as error_count,
    SUM(CASE WHEN retried = 1 THEN 1 ELSE 0 END) as retried_count,
    SUM(CASE WHEN retried = 0 THEN 1 ELSE 0 END) as failed_count
FROM migration_errors
GROUP BY error_type
ORDER BY error_count DESC;

-- Performance metrics
SELECT
    DATE(start_time) as migration_date,
    AVG(records_per_second) as avg_throughput,
    MAX(records_per_second) as peak_throughput,
    MIN(records_per_second) as min_throughput,
    AVG(memory_usage_mb) as avg_memory,
    AVG(cpu_usage_percent) as avg_cpu
FROM migration_performance
GROUP BY DATE(start_time)
ORDER BY migration_date DESC;
```

### Common Issues and Solutions

#### Issue 1: Out of Memory Errors

**Symptoms:**

```
ERROR: Java heap space
Memory available: 1.2 GB / Required: 2.5 GB
```

**Solution:**

```yaml
# Reduce batch size in DLoader configuration
performance:
  batch_size: 2000 # Reduced from 10000
  parallel_threads: 2 # Reduced from 8

# Or increase JVM heap
java_options: "-Xmx4g -Xms2g"
```

#### Issue 2: Network Timeouts

**Symptoms:**

```
ERROR: Connection timeout after 300 seconds
Last processed batch: 45 / 100
```

**Solution:**

```yaml
# Increase timeout and add connection pooling
source:
  options:
    connection_timeout: 600 # Increased from 300
    pool_size: 20

target:
  options:
    max_pool_size: 20
    min_pool_size: 10
    max_idle_time: 900
```

#### Issue 3: Data Transformation Failures

**Symptoms:**

```
ERROR: Transformation failed for record 1000000
  Reason: NULL value in required field 'email'
  Status: Skipped
```

**Solution:**

```yaml
# Add preprocessing transformations
transformations:
  email:
    - type: "null_replacement"
      value: "no-email@example.com"
    - type: "lowercase"
    - type: "trim"

# Or adjust validation
validation:
  post_migration:
    allow_null_fields: ["email"]
    null_field_action: "replace"
```

#### Issue 4: Slow Denormalization

**Symptoms:**

```
WARNING: Denormalization phase taking 2 hours for 10 million orders
  Orders processed: 3 million / 10 million
  Estimated time remaining: 1.3 hours
```

**Solution:**

```yaml
# Optimize denormalization
denormalization:
  # Use batch joins instead of row-by-row
  batch_mode: true
  batch_size: 10000

  # Cache related data
  cache_enabled: true
  cache_size_mb: 1000

  # Use indexes for faster lookups
  use_indexes: true
  create_temp_indexes: true
```

---

## Reference Documentation

### DLoader CLI Commands

```bash
# Start migration
dloader migrate --config migration.yaml --mode full

# Start migration with resume capability
dloader migrate --config migration.yaml --mode full --checkpoint-dir /var/checkpoints

# Validate migration
dloader validate --config migration.yaml --source-db source --target-db target

# Generate migration report
dloader report --from-date 2024-01-15 --to-date 2024-01-16 --output migration_report.html

# Check migration status
dloader status --migration-id migration-001

# Rollback migration
dloader rollback --migration-id migration-001 --target-db target
```

### Important Metrics to Track

| Metric                   | Target  | Warning Threshold | Critical Threshold |
| ------------------------ | ------- | ----------------- | ------------------ |
| Throughput (records/sec) | 10,000+ | < 5,000           | < 1,000            |
| Error Rate (%)           | < 0.1%  | > 0.5%            | > 1%               |
| Memory Usage (%)         | 60-70%  | > 85%             | > 95%              |
| CPU Usage (%)            | 60-75%  | > 90%             | > 98%              |
| Network Latency (ms)     | < 50    | > 100             | > 500              |
| Data Validation (%)      | 100%    | > 99%             | < 95%              |

---

_End of Practical DLoader Implementation Guide_
