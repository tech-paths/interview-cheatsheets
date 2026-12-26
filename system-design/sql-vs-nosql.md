# SQL vs NoSQL Databases: Which Should You Choose for System Design?

> A complete guide to choosing between relational (SQL) and non-relational (NoSQL) databases. Compare ACID vs BASE, scaling strategies, and real-world database examples.
> **Topic:** System Design · **Read time:** 5 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/sql-vs-nosql)**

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

## Key Takeaway

| | SQL | NoSQL |
|---|---|---|
| Schema | Fixed | Flexible |
| Transactions | ACID | Eventual (usually) |
| Scaling | Vertical (mostly) | Horizontal |
| Queries | Flexible (any JOIN) | Limited to access patterns |
| Best for | Relational, transactional | Scale, flexibility, specific patterns |

**Default to SQL** (PostgreSQL) unless you have a specific reason not to. It handles most use cases well and is easier to reason about. Add NoSQL databases when you hit specific limitations.

---

📌 **Full visual guide & structured path:** [TechPaths — SQL vs NoSQL Databases: Which Should You Choose for System Design?](https://www.techpaths.dev/blog/sql-vs-nosql) · [Browse Learning Paths](https://www.techpaths.dev/learn)
