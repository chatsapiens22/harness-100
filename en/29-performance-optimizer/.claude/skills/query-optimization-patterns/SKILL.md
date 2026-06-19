---
name: query-optimization-patterns
description: "Database performance optimization guide covering SQL/NoSQL query optimization patterns, execution plan analysis, index strategy, N+1 problem resolution, and more. Use this skill for database query performance improvement such as 'query optimization', 'execution plan', 'EXPLAIN', 'index design', 'N+1 problem', 'slow query', 'DB performance'. It strengthens the DB performance analysis capability of bottleneck-analyst and optimization-engineer. However, full system profiling and benchmark execution are out of scope for this skill."
---

# Query Optimization Patterns — query optimization pattern guide

A methodology for systematically analyzing and optimizing database query performance.

## Execution plan analysis

### Reading PostgreSQL EXPLAIN

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT o.*, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE o.created_at > '2024-01-01'
ORDER BY o.total_amount DESC
LIMIT 10;
```

### Interpreting key indicators

| Indicator | Meaning | Warning sign |
|------|------|----------|
| **Seq Scan** | Full table scan | When it occurs on a large table |
| **Nested Loop** | Row-by-row join | When the outer table is large |
| **Hash Join** | Hash-based join | Uses disk when work_mem is exceeded |
| **Sort** | Sorting | External sort when memory is exceeded |
| **Bitmap Heap Scan** | Index → table access | Performance drop on a lossy bitmap |
| **actual time** | Actual elapsed time | First-row vs all-rows difference |
| **rows** | estimated vs actual difference | A 10x+ difference → refresh statistics |

### Detecting risky patterns

```
❌ Seq Scan on large_table (rows=10000000)
   → index needs to be added

❌ Sort Method: external merge (Disk: 256MB)
   → increase work_mem or sort by index

❌ Nested Loop (actual rows=1000000)
   → switch to Hash Join or Merge Join

❌ estimated=100 actual=100000
   → run ANALYZE to refresh statistics
```

## Index strategy

### Use by index type

| Index type | Suitable case | Unsuitable case |
|------------|-----------|-------------|
| B-Tree (default) | Equality, range, sort | Arrays, JSON, full-text search |
| Hash | Equality comparison only | Range queries |
| GIN | Arrays, JSONB, full-text search | Simple equality/range |
| GiST | Geospatial, range types | Simple scalars |
| BRIN | Physically sorted data | Random distribution |

### Composite index design principle

```sql
-- Leftmost Prefix rule
CREATE INDEX idx_orders ON orders(status, created_at, customer_id);

-- Queries this index covers:
✅ WHERE status = 'PAID'
✅ WHERE status = 'PAID' AND created_at > '2024-01-01'
✅ WHERE status = 'PAID' AND created_at > '2024-01-01' AND customer_id = 123
❌ WHERE created_at > '2024-01-01'  (status missing)
❌ WHERE customer_id = 123          (status, created_at missing)

-- Criteria for column ordering:
-- 1. Equality-condition columns first (the more selective ones)
-- 2. Range-condition columns next
-- 3. ORDER BY columns last
```

### Covering index

```sql
-- Complete the query with the index alone, without table access
CREATE INDEX idx_covering ON orders(status, created_at) INCLUDE (total_amount);

SELECT total_amount FROM orders
WHERE status = 'PAID' AND created_at > '2024-01-01';
-- Index Only Scan occurs → no heap access needed
```

## N+1 problem resolution

### Problem diagnosis

```python
# N+1 pattern (slow!)
orders = Order.objects.filter(status="PAID")  # query 1
for order in orders:
    print(order.customer.name)  # query N (one per order)
# Total queries: 1 + N

# Resolve with Eager Loading
orders = Order.objects.filter(status="PAID").select_related("customer")  # query 1 (JOIN)
# or
orders = Order.objects.filter(status="PAID").prefetch_related("items")  # query 2 (IN)
```

### Resolution by ORM

| ORM | N+1 resolution | Method |
|-----|---------|------|
| Django | `select_related` / `prefetch_related` | FK JOIN / Reverse IN |
| SQLAlchemy | `joinedload` / `subqueryload` | JOIN / subquery |
| TypeORM | `relations` / `@JoinColumn` | eager/lazy configuration |
| Prisma | `include` | automatic batching |
| JPA | `@EntityGraph` / `JOIN FETCH` | JPQL/Criteria |

## Pagination optimization

| Method | SQL | Performance | Suitable |
|------|-----|------|------|
| OFFSET | `LIMIT 20 OFFSET 10000` | O(N) — slow | Small scale, early pages |
| Keyset | `WHERE id > 1000 LIMIT 20` | O(1) — fast | Large scale, infinite scroll |
| Cursor | Encrypted keyset | O(1) | API, client-facing |

```sql
-- OFFSET (from the 10000th → scans 10000 rows then discards them)
SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 10000;

-- Keyset (jumps straight to the position)
SELECT * FROM orders WHERE id > 10000 ORDER BY id LIMIT 20;
```

## Query anti-patterns

| Anti-pattern | Problem | Resolution |
|---------|------|------|
| `SELECT *` | Transfers unnecessary columns | Specify only the needed columns |
| `WHERE func(column)` | Cannot use the index | Move the transformation to the constant side |
| `LIKE '%keyword%'` | Full scan | Full-text search index (GIN) |
| Subquery IN (large) | Slow execution | Switch to JOIN |
| Implicit type conversion | Invalidates the index | Match the types |

## Query optimization checklist

- [ ] Run EXPLAIN ANALYZE and check the execution plan
- [ ] Check whether a Seq Scan is intentional (small data is OK)
- [ ] Check the estimated vs actual rows difference
- [ ] Whether the needed index exists
- [ ] Check there is no N+1 query pattern
- [ ] Check that pagination is keyset-based
- [ ] Remove unnecessary ORDER BY / DISTINCT
- [ ] Check that the transaction scope is minimal
