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
