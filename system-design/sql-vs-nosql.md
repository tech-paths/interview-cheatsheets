# SQL vs NoSQL Databases: Which Should You Choose for System Design?

> A complete guide to choosing between relational (SQL) and non-relational (NoSQL) databases. Compare ACID vs BASE, scaling strategies, and real-world database examples.
> **Topic:** System Design · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/sql-vs-nosql)**

## The Core Difference

**SQL databases** (relational) store data in tables with a fixed schema. Relationships between data are defined upfront. They enforce ACID transactions.

**NoSQL databases** store data in flexible formats — documents, key-value pairs, wide columns, or graphs. Schema is flexible. They typically trade consistency for scale and performance.

Neither is universally better. The right choice depends on your data model, access patterns, and scale requirements.

---

## SQL Databases

### How they work

Data is organized into tables (rows and columns). Relationships are expressed through foreign keys and joins.

```sql
-- Users table
id | name  | email
1  | Alice | alice@example.com

-- Orders table
id | user_id | total | created_at
1  | 1       | 99.99 | 2025-01-01
```

### Strengths

- **ACID transactions** — safe for financial and transactional data
- **Flexible queries** — JOIN across any tables, aggregate, filter, sort
- **Schema enforcement** — data integrity guaranteed at the DB level
- **Mature tooling** — decades of optimization, monitoring, and operational knowledge
- **Normalization** — no data duplication, single source of truth

### Weaknesses

- **Rigid schema** — changing schema requires migrations
- **Horizontal scaling is hard** — sharding relational data is complex
- **Object-relational impedance mismatch** — mapping objects to tables adds complexity
- **Performance at extreme scale** — joins across billions of rows get slow

### Best for

- Financial systems, e-commerce, ERP
- Any system where data relationships are complex
- When you need ad-hoc queries and reporting
- When data integrity is critical

**Examples:** PostgreSQL, MySQL, SQLite, Oracle, SQL Server

---

## NoSQL Databases

NoSQL is not one thing — it's four distinct types, each optimized for different use cases.

### 1. Document Stores

Store data as JSON/BSON documents. Each document can have a different structure.

```json
{
  "_id": "user_123",
  "name": "Alice",
  "address": { "city": "Mumbai", "zip": "400001" },
  "orders": [{ "id": "ord_1", "total": 99.99 }]
}
```

**Strengths:** Flexible schema, natural fit for object-oriented data, easy to scale reads
**Weaknesses:** No joins (must denormalize), eventual consistency by default
**Use when:** Content management, user profiles, product catalogs
**Examples:** MongoDB, CouchDB, Firestore

---

### 2. Key-Value Stores

The simplest NoSQL type — a giant hash map. Store and retrieve values by key.

```
SET user:123:session "abc123xyz" EX 3600
GET user:123:session → "abc123xyz"
```

**Strengths:** Extremely fast (O(1) reads/writes), simple, scales easily
**Weaknesses:** No query capability beyond key lookup, no relationships
**Use when:** Caching, sessions, rate limiting, leaderboards
**Examples:** Redis, DynamoDB (as key-value), Memcached

---

### 3. Wide-Column Stores

Store data in tables but columns can vary per row and are grouped into column families. Optimized for writes and time-series data.

```
Row key: user_123
  activity:2025-01-01 → "login"
  activity:2025-01-02 → "purchase"
  activity:2025-01-03 → "logout"
```

**Strengths:** Massive write throughput, excellent for time-series, scales to petabytes
**Weaknesses:** Limited query patterns, no joins, eventual consistency
**Use when:** IoT data, activity feeds, analytics, time-series
**Examples:** Cassandra, HBase, Google Bigtable

---

### 4. Graph Databases

Store data as nodes and edges. Optimized for traversing relationships.

```
(Alice) -[FOLLOWS]→ (Bob)
(Bob) -[FOLLOWS]→ (Charlie)
Query: Who does Alice follow transitively?
```

**Strengths:** Natural for relationship-heavy data, fast graph traversals
**Weaknesses:** Niche use case, harder to scale, less tooling
**Use when:** Social networks, recommendation engines, fraud detection, knowledge graphs
**Examples:** Neo4j, Amazon Neptune, ArangoDB

---

## Decision Framework

Ask these questions in order:

### 1. Do you need ACID transactions?
- Yes → SQL (or NewSQL like CockroachDB)
- No → continue

### 2. What is your data model?
- Relational with complex joins → SQL
- Documents/objects → Document store (MongoDB)
- Simple key lookups → Key-value (Redis, DynamoDB)
- Time-series or write-heavy → Wide-column (Cassandra)
- Highly connected data → Graph (Neo4j)

### 3. What are your scale requirements?
- Moderate scale, complex queries → SQL
- Massive write scale → Cassandra, DynamoDB
- Massive read scale → Redis + SQL (cache layer)

### 4. How flexible is your schema?
- Schema changes frequently → Document store
- Schema is stable → SQL

---

## Common Combinations in Production

Most large systems use multiple databases:

| Data | Database | Why |
|---|---|---|
| Users, orders, payments | PostgreSQL | ACID, relational |
| Sessions, rate limits | Redis | Fast key-value |
| Product search | Elasticsearch | Full-text search |
| Activity/events | Cassandra | High write throughput |
| Recommendations | Neo4j | Graph traversal |

---

## Scaling Patterns: How SQL & NoSQL Grow

A common interview myth is "SQL can't scale." Modern teams push PostgreSQL to tens of thousands of QPS before ever touching sharding:

| Scaling Lever | SQL (Postgres / MySQL) | NoSQL (DynamoDB / Cassandra) |
|---|---|---|
| **Indexes** | B-tree, GIN, partial indexes ([Database Indexing](/blog/database-indexing)) | Partition key + sort key; secondary indexes cost extra |
| **Read scaling** | Read replicas + [Caching Strategies](/blog/caching-strategies) | Built-in multi-replica reads (tunable consistency) |
| **Write scaling** | Vertical + partitioning / sharding | Horizontal by partition key via [Consistent Hashing](/blog/consistent-hashing) |
| **Extreme scale** | Citus / Vitess / NewSQL (CockroachDB, Spanner) | Native multi-region distribution out of the box |

---

## Common Database Selection Mistakes

1. **Picking MongoDB "to avoid schema migrations":** Schema flexibility never disappears — it just moves from the database into scattered `if (doc.oldField)` checks inside your application code.
2. **Choosing NoSQL before defining query patterns:** In Cassandra or DynamoDB, you design tables **around exact queries** — ad-hoc filters or unexpected `GROUP BY` reports later can force expensive full-table scans or a complete data rewrite.
3. **Storing unbounded arrays inside documents:** Embedding an ever-growing list of comments or orders inside one user document hits size limits (e.g., MongoDB's 16 MB BSON cap) and causes massive write amplification.
4. **Overlooking relational JSONB:** PostgreSQL's `JSONB` (with GIN indexes) handles semi-structured metadata cleanly *inside* an [ACID](/blog/acid-vs-base) relational database — giving you both flexibility and joins when you only need flexible attributes on a few columns.
5. **Forgetting the CAP trade-off:** Distributed NoSQL databases optimize for availability and partition tolerance — read [CAP Theorem](/blog/cap-theorem) before assuming replicas always return the latest write.

---

## Key Takeaway

| | SQL | NoSQL |
|---|---|---|
| Schema | Fixed (plus optional `JSONB`) | Flexible |
| Transactions | [ACID](/blog/acid-vs-base) | BASE / eventual (usually) |
| Scaling | Vertical + replicas + sharding | Horizontal by partition key |
| Queries | Flexible (any JOIN) | Designed around access patterns |
| Best for | Relational, transactional | Scale, flexibility, specialized patterns |

**Default to SQL** (PostgreSQL) unless you have a concrete access pattern, write-throughput bottleneck, or multi-region availability requirement. Add NoSQL stores intentionally as polyglot persistence when they solve a proven bottleneck.

**Continue learning:** Deepen consistency models in [ACID vs BASE](/blog/acid-vs-base) and [CAP Theorem](/blog/cap-theorem), speed up queries with [Database Indexing](/blog/database-indexing) and [Database Replication](/blog/database-replication), and review partitioning in [Consistent Hashing](/blog/consistent-hashing) and [Introduction to System Design](/blog/introduction-to-system-design).

---

📌 **Full visual guide & structured path:** [TechPaths — SQL vs NoSQL Databases: Which Should You Choose for System Design?](https://www.techpaths.dev/blog/sql-vs-nosql) · [Browse Learning Paths](https://www.techpaths.dev/learn)
