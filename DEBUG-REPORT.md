# Debugging Production Database Failures - Investigation Report

## Bug 1: Orders with no associated customer record
**Symptom:** Some orders appear in the system with no associated customer record.

**Reproduction Query:**
```sql
SELECT o.id AS order_id, o.customer_id, c.name AS customer_name, o.status, o.total
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.id
WHERE c.id IS NULL;
```

**Result:**
| order_id | customer_id | customer_name | status    | total |
|----------|-------------|---------------|-----------|-------|
| 3        | 9999        | NULL          | completed | 50.00 |
| 4        | 9999        | NULL          | pending   | 75.00 |

**Data Flow Trace:**
The `null` customer name in the API response comes from the `GET /orders` route, which performs a `LEFT JOIN` between `orders` and `customers`. The `orders.customer_id` column contained a value (`9999`) that did not correspond to any valid `id` in the `customers` table. This bad data was written by a `POST /orders` request, which inserts directly into the `orders` table without validating that the `customer_id` exists in the database.

**Root Cause:**
The `orders` table has no `FOREIGN KEY` constraint on the `customer_id` column referencing the `customers` table, allowing orphaned records to be created.

**Fix Applied:**
Added a FOREIGN KEY constraint to the `schema.sql` file:
```sql
customer_id INTEGER REFERENCES customers(id),
```
This prevents the insertion of any `customer_id` that does not exist in the `customers` table.

**Validation:**
After the schema fix, re-running the reproduction query returns no results (clean data).
Attempting a bad insert:
```sql
INSERT INTO orders (customer_id, status, total) VALUES (9999, 'pending', 50.00);
```
Result: Blocked with a foreign key constraint violation error.


## Bug 2: Products showing negative inventory counts
**Symptom:** Certain products show negative inventory counts after order processing.

**Reproduction Query:**
```sql
SELECT id, name, sku, inventory_count, price
FROM products
WHERE inventory_count < 0;
```

**Result:**
| id | name               | sku     | inventory_count | price |
|----|--------------------|---------|-----------------|-------|
| 2  | Wireless Mouse     | SKU-002 | -3              | 25.00 |
| 3  | USB-C Cable (1m)   | SKU-003 | -5              | 12.50 |

**Data Flow Trace:**
The negative inventory is visible in the `GET /products` route. The value is modified during order processing via `POST /order_items` (or `PATCH /products/:id/inventory`), which executes an `UPDATE products SET inventory_count = inventory_count - $1` query. The application logic lacks a check to ensure the resulting `inventory_count` does not fall below zero, allowing the database to write a negative value.

**Root Cause:**
The `products` table has no `CHECK` constraint on the `inventory_count` column to enforce that the value must be greater than or equal to zero.

**Fix Applied:**
Added a CHECK constraint to the `schema.sql` file:
```sql
inventory_count INTEGER DEFAULT 0 CHECK (inventory_count >= 0),
```
This guarantees that any `UPDATE` or `INSERT` resulting in a negative inventory will be rejected at the database level.

**Validation:**
After the schema fix, re-running the reproduction query returns no results (clean data).
Attempting a bad insert/update:
```sql
UPDATE products SET inventory_count = -1 WHERE id = 1;
```
Result: Blocked with a check constraint violation error.


## Bug 3: Completed orders showing pending payment status
**Symptom:** Some completed orders show payment status as pending or have multiple ambiguous payment records.

**Reproduction Query:**
```sql
SELECT order_id, COUNT(*) as payment_count, string_agg(status, ', ') as statuses, SUM(amount) as total_amount
FROM payments
GROUP BY order_id
HAVING COUNT(*) > 1;
```

**Result:**
| order_id | payment_count | statuses           | total_amount |
|----------|---------------|--------------------|--------------|
| 1        | 2             | pending, completed | 229.98       |

**Data Flow Trace:**
The multiple statuses are visible in `GET /payments/:orderId`. The issue occurs when the `POST /payments` route is hit multiple times for the same order (e.g., due to a client retry). The route inserts a new record into the `payments` table without verifying whether a payment record for that `order_id` already exists.

**Root Cause:**
The `payments` table has no `UNIQUE` constraint on the `order_id` column, allowing multiple payment records to be inserted for a single order.

**Fix Applied:**
Added a UNIQUE constraint to the `schema.sql` file:
```sql
order_id INTEGER NOT NULL UNIQUE,
```
This ensures strictly one payment record exists per order, avoiding duplicate or conflicting payment states.

**Validation:**
After the schema fix, re-running the reproduction query returns no results (clean data).
Attempting a bad insert:
```sql
-- Assuming a payment for order_id 1 already exists
INSERT INTO payments (order_id, amount, status) VALUES (1, 100.00, 'pending');
```
Result: Blocked with a unique constraint violation error.
