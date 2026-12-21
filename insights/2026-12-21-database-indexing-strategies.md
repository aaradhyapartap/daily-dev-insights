# 📌 Database indexing strategies
*December 21, 2026 · Daily Dev Insight*

## 🧠 Overview

An index is a trade: you pay with disk space and slower writes, and you get faster reads. Most performance problems I see in production aren't "we need a bigger database." They're "we're asking the database to scan 40 million rows to find 12." A well-chosen index turns an O(n) scan into an O(log n) lookup, and that difference often decides whether a query takes 2 ms or 20 seconds.

The hard part isn't knowing that indexes exist. It's choosing *which* ones. Every index must be updated on every INSERT, UPDATE, and DELETE that touches its columns. Adding an index for every slow query leads to a table with 14 indexes, sluggish writes, and a query planner that ignores half of them. Good indexing starts from your actual query patterns, not your schema.

Think of indexes as a model of your workload. Look at your `WHERE`, `JOIN`, and `ORDER BY` clauses, measure with `EXPLAIN`, and build the smallest set of indexes that serves your hot paths. Revisit them as the workload changes, because an index that mattered a year ago may now be dead weight.

## 💡 Key Concepts

- **Composite index column order matters.** An index on `(user_id, created_at)` serves `WHERE user_id = ?` and `WHERE user_id = ? ORDER BY created_at`, but not `WHERE created_at > ?` alone. Put equality columns first, then range or sort columns.
- **Selectivity drives usefulness.** An index on a boolean column rarely helps, since the planner would rather scan the table. High-cardinality columns like email or order ID are the best candidates.
- **Covering indexes avoid table lookups.** If the index contains every column the query needs, the database answers from the index alone (an "index-only scan").
- **Partial indexes are underused.** Indexing only `WHERE status = 'pending'` gives you a tiny, fast index for the rows you actually query.
- **Indexes aren't free.** Each one costs storage, write latency, and vacuum/maintenance time. Drop unused ones.

## 🐍 Python Example

This uses SQLite's built-in `sqlite3` module to show how a composite index changes the query plan and the timing.

```python
import sqlite3
import random
import time

conn = sqlite3.connect(":memory:")
cur = conn.cursor()
cur.execute("""CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    user_id INTEGER,
    status TEXT,
    created_at INTEGER)""")

# Seed 300k rows of fake data
rows = [(random.randint(1, 5000), random.choice(["new", "paid", "shipped"]),
         random.randint(1_600_000_000, 1_700_000_000)) for _ in range(300_000)]
cur.executemany(
    "INSERT INTO orders (user_id, status, created_at) VALUES (?, ?, ?)", rows)
conn.commit()

QUERY = """SELECT id, created_at FROM orders
           WHERE user_id = 42 ORDER BY created_at DESC LIMIT 10"""

def bench(label):
    # Show the planner's strategy, then time 200 runs
    plan = cur.execute("EXPLAIN QUERY PLAN " + QUERY).fetchall()
    start = time.perf_counter()
    for _ in range(200):
        cur.execute(QUERY).fetchall()
    ms = (time.perf_counter() - start) * 1000 / 200
    print(f"{label}: {ms:.3f} ms/query\n  plan: {plan[0][-1]}")

bench("No index       ")

# Equality column first, then the sort column, so no separate sort step is needed
cur.execute("CREATE INDEX idx_orders_user_created ON orders (user_id, created_at)")
bench("Composite index")

# Partial index: tiny, and only covers rows we care about
cur.execute("CREATE INDEX idx_orders_new ON orders (created_at) WHERE status = 'new'")
conn.close()
```

## 🟨 JavaScript Example

This uses `better-sqlite3` (`npm i better-sqlite3`) to audit queries and flag full table scans, which makes a good CI check.

```javascript
const Database = require("better-sqlite3");
const db = new Database(":memory:");

db.exec(`
  CREATE TABLE events (
    id INTEGER PRIMARY KEY,
    tenant_id INTEGER,
    type TEXT,
    ts INTEGER
  );
`);

// Seed some data inside a transaction (much faster than individual inserts)
const insert = db.prepare("INSERT INTO events (tenant_id, type, ts) VALUES (?, ?, ?)");
db.transaction(() => {
  for (let i = 0; i < 100000; i++) {
    insert.run(Math.floor(Math.random() * 500), i % 3 ? "view" : "click", i);
  }
})();

// Return true if the planner reports a full table scan
function usesFullScan(sql, params = []) {
  const plan = db.prepare(`EXPLAIN QUERY PLAN ${sql}`).all(...params);
  return plan.some((step) => /^SCAN/.test(step.detail));
}

const hotQueries = [
  "SELECT * FROM events WHERE tenant_id = ? AND ts > ?",
  "SELECT COUNT(*) FROM events WHERE tenant_id = ?",
];

function audit(label) {
  console.log(`--- ${label}`);
  for (const q of hotQueries) {
    const flag = usesFullScan(q, [7, 5000]) ? "❌ SCAN" : "✅ INDEX";
    console.log(flag, q);
  }
}

audit("before");
// Equality column first, range column second
db.exec("CREATE INDEX idx_events_tenant_ts ON events (tenant_id, ts)");
audit("after");
```

## ⚖️ When To Use / When To Avoid

| Situation | Verdict |
|---|---|
| Read-heavy table with selective filters | ✅ Index aggressively |
| Foreign key columns used in joins | ✅ Almost always index these |
| Queries that filter a small subset (e.g. pending jobs) | ✅ Use partial indexes |
| Write-heavy ingestion tables (logs, metrics) | ⚠️ Keep indexes minimal |
| Low-cardinality columns (boolean, small enums) | ❌ Usually useless alone |
| Small tables (a few thousand rows) | ❌ A scan is already fast |
| Redundant prefixes, e.g. `(a)` when `(a, b)` exists | ❌ Drop the narrower one |

My rule of thumb is to never add an index without an `EXPLAIN` output that justifies it, and to review index usage statistics (`pg_stat_user_indexes` in Postgres) quarterly.

## 📚 Further Reading

- [Use The Index, Luke](https://use-the-index-luke.com/): the best free guide to SQL indexing
- [PostgreSQL Documentation: Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [SQLite Query Planner](https://www.sqlite.org/queryplanner.html)
- [MySQL Optimization and Indexes](https://dev.mysql.com/doc/refman/8.0/en/optimization-indexes.html)
- [Python sqlite3 module docs](https://docs.python.org/3/library/sqlite3.html)

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*