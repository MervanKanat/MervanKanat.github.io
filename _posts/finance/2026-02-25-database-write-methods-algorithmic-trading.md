---
title: "Database Write Methods for Algorithmic Trading Systems — Research Summary"
categories:
  - Finance
  - Trading
tags:
  - Algorithmic Trading
  - Database
  - SQL
  - PostgreSQL
  - ORM
  - Event Sourcing
  - Performance
  - Quant
math: false
image:
  path: /assets/images/finance/cover.png
  alt: "Database Write Methods for Algorithmic Trading Systems"
---

A comprehensive research summary on database write methods for algorithmic trading systems — from stored procedures to event sourcing, with performance benchmarks and decision matrices.

---

## 1. Stored Procedures

**What:** Storing and executing SQL code inside the database. Oracle PL/SQL, SQL Server T-SQL, PostgreSQL PL/pgSQL.

**Pros:**
- Pre-compiled execution plans → fast for heavy batch operations
- Reduced network round-trips (data never leaves the DB)
- A payments system case study (2025) showed batch query time dropping from 3 seconds to 300ms

**Cons:**
- Conflicts with microservice architecture (logic locked into the DB)
- Unit testing, version control, CI/CD nearly impossible
- Vendor lock-in: migrating from Oracle to Postgres = rewriting all SPs
- Modern databases already cache execution plans for parameterized queries, erasing the old SP speed advantage
- CockroachDB explicitly chose not to support stored procedures

**Exception — DB-side atomic accounting:**
For scenarios where balance updates + margin checks + ledger entries + position netting must be guaranteed within a single transaction, some teams consciously choose SPs. Even if the application crashes, DB state remains consistent. In DB-centric risk systems, SPs aren't inherently "bad" — they can be a deliberate trade-off.

**Verdict:** Don't use if building a microservice + app-side logic architecture. Can be justified in DB-centric accounting/risk scenarios. If they already exist and work, don't touch them.

---

## 2. Inline SQL

**What:** Writing SQL strings directly in application code. The simplest and oldest method. In Python: `cursor.execute("SELECT * FROM trades WHERE symbol = 'AAPL'")`.

**Pros:**
- Zero abstraction, zero learning curve
- Fastest path for small scripts, one-off queries, prototypes
- If you know SQL, you just write it — no layers in between

**Cons:**
- **SQL injection risk:** Passing parameters via string concatenation (`f"WHERE symbol = '{user_input}'"`) → security vulnerability
- SQL inside strings → no IDE syntax highlighting, no autocomplete
- Readability drops as queries grow (multi-line strings)
- No type safety, errors explode at runtime

**Note:** Modern drivers (asyncpg, psycopg3) automatically use prepared statement caching for parameterized queries. asyncpg implements an LRU statement cache. So if you're writing inline + parameterized, the execution plan difference vs SPs is practically negligible. The real difference is in code organization and maintainability.

**Inline SQL vs Parameterized SQL:**

```python
# Inline SQL (dangerous)
cursor.execute(f"SELECT * FROM trades WHERE symbol = '{symbol}'")

# Parameterized SQL (safe)
await conn.fetch("SELECT * FROM trades WHERE symbol = $1", symbol)
```

Both are "writing SQL in code," but the parameterized version uses prepared statements, is immune to injection, and gets cached on the DB side.

**When to use:**
- Quick prototypes, one-off data scripts
- Analysis in Jupyter notebooks
- Small CLI tools

**When NOT to use:**
- Production trading systems (injection risk)
- High-throughput pipelines (you lose prepared statement benefits)
- Team projects (poor maintainability)

**Verdict:** Inline SQL should yield to parameterized SQL in production. But conceptually, it represents the idea of "writing SQL in application code" and is the ancestor of all non-SP methods.

---

## 3. Raw Parameterized SQL (asyncpg / psycopg2)

**What:** Writing `$1, $2` parameterized SQL directly from Python. No ORM or abstraction layer.

**Pros:**
- asyncpg average latency: **~0.35ms** (SQLAlchemy ORM: ~1.2ms → 3.4x difference)
- 100K row bulk insert: asyncpg executemany **~0.21s**, ORM **~6.9s** (33x difference)
- Every SQL line is visible, optimizable with `EXPLAIN ANALYZE`
- Window functions, CTEs, lateral joins → all written natively
- N+1 query problem impossible (you write the SQL yourself)

**Who uses it:**
- Two Sigma: dbt + raw SQL (on BigQuery, managing SQL as version-controlled code)
- Man Group: ArcticDB (built a custom DB from scratch for time-series)
- KDB+ (Goldman Sachs, Morgan Stanley, JP Morgan): no ORM concept, raw `q` queries

**When to use:**
- Trading hot path (order execution, position updates)
- Time-series queries, tick data
- Any performance-critical path

**Python stack:** `FastAPI + asyncpg + Pydantic`

---

## 4. ORM (SQLAlchemy ORM / Django ORM / Hibernate)

**What:** A layer that automatically maps Python/Java objects ↔ DB tables. `session.add(trade)` → generates INSERT underneath.

**Pros:**
- CRUD operations are very fast to write
- Relationship management, migration tooling (Alembic)
- Load a 20-entity object graph → modify → save: single transaction

**Cons (in a trading context):**
- **Object hydration overhead:** Every row → full Python/Java object conversion (reflection, type conversion, identity map). Becomes a bottleneck at 30K rows.
- **Change tracking:** Every flush scans the entire identity map comparing original vs current values
- **N+1 query:** Fetching 100 orders with their trades → ORM fires 101 queries (1 main + 100 lazy loads). A single JOIN returns the same data in 14ms; N+1 takes 42ms reading 13,889 rows.
- **Unpredictable SQL:** You can't control the SQL the ORM generates
- **Limited window function / CTE support:** Nearly nonexistent in Django ORM, available but verbose in SQLAlchemy ORM

**Django ORM specifically:**
- Model-centric, no custom SQL interface
- Even the fintech consultancy Django Stars drops Django ORM in favor of SQLAlchemy Core for analytics workloads

**When to use:**
- Admin panels, back-office CRUD
- User management, settings
- Rapid prototyping, internal tooling

**When NOT to use:**
- Trading hot path
- High-throughput data pipelines
- Complex analytics queries

**Important nuance:** 95% of fintech systems are not HFT. Most retail trading backends are consistency-bound, not latency-bound. If broker API latency is already 30–200ms, ORM's 1ms overhead isn't critical. Where ORM truly dies: bulk data, analytics, and time-series queries.

---

## 5. Query Builder (SQLAlchemy Core / jOOQ / Knex.js)

**What:** A type-safe, composable query constructor that stays close to SQL. No object mapping like ORM, but injection protection and IDE autocomplete included.

**Pros:**
- Generated SQL is predictable and optimizable
- Can share schema definitions with ORM (SQLAlchemy Core + Declarative)
- Returns lightweight Row objects (not tracked entities)
- A fintech team reported ~700ms → ~150ms (3x improvement) switching from SQLAlchemy ORM to Core on time-series queries

**Who uses it:**
- Revolut: jOOQ (not Hibernate) + PgExposed (their own lightweight SQL DSL in Kotlin)
- The vast majority of Python fintech teams: SQLAlchemy Core 2.0+

**How SQLAlchemy Core works in Python:**
- Schema: Define with Declarative (Alembic migrations stay the same)
- Queries: Execute Core queries via `MyModel.__table__`
- Driver: asyncpg backend via `create_async_engine`
- Results: Row objects (not ORM entities, no change tracking)

**In other languages:**
- Java/Kotlin: jOOQ (compile-time type safety, generated code)
- Node.js: Knex.js (fluent chainable API)

**When to use:**
- Application-level queries (strategy performance, risk calculation)
- Anywhere you want type-safety without ORM overhead
- The sweet spot for modern fintech backends

---

## 6. Event Sourcing + CQRS

**What:** Instead of storing only current state, recording every change as an immutable, append-only event. State = sequential replay of events. CQRS separates writing (event store) from reading (query model).

**Pros:**
- **Audit trail:** Every operation recorded, regulatory compliance (MiFID II, SEC)
- **Temporal queries:** Reconstruct portfolio state from 3 months ago
- **Deterministic replay:** Debug production bugs by replaying events
- **Append-only performance:** No UPDATE/DELETE → no index contention

**Who uses it:**
- LMAX Exchange: 6 million orders per second, no DB in the hot path (in-memory). Disruptor pattern with <50ns inter-thread latency. Durability via event journaling.
- Revolut: Uses PostgreSQL as their event store (instead of Kafka). Reason: "the relational DB based solution is easy to maintain, customize, and query"

**Simple Postgres event store:**

```sql
CREATE TABLE events (
    sequence_num  bigserial PRIMARY KEY,
    stream_id     uuid,
    event_type    text,
    data          jsonb,
    created_at    timestamptz DEFAULT NOW()
);
```

**Cons:**
- Eventual consistency (delay between write and read models)
- Snapshot management (to avoid replaying thousands of events every time)
- Event schema evolution (old event formats)
- Complexity escalates quickly, debugging gets harder

**Important warning:** LMAX = HFT engine, no DB in the hot path. Most startups over-engineer event sourcing. For many trading systems, an append-only `trade_events` table is sufficient — full CQRS is not required.

**When to use:**
- Trade execution audit trail
- Compliance / regulatory logging
- Position reconstruction (returning to any point in time)
- Event-driven microservice architecture

---

## Decision Matrix

| System Layer | Method | Why |
|---|---|---|
| Trading hot path | asyncpg raw SQL | Sub-ms latency, full control |
| Application queries | SQLAlchemy Core | Type-safe, predictable performance |
| Admin / back-office | SQLAlchemy ORM / Django ORM | Developer velocity |
| Audit & compliance | Event sourcing (Postgres) | Immutable history, regulation |
| Legacy batch | Stored procedures | If it works, don't touch it |

---

## Choosing by Trade Volume, Trade Count, and Organization Size

### By Daily Trade Count

| Daily Trades | Profile | Recommended Method | Why |
|---|---|---|---|
| < 5,000 | Individual trader, small fund, early startup | ORM or Core, doesn't matter | Not even 0.05 trades/sec. Correctness matters, not latency. |
| 5,000 – 50,000 | Growing fund, prop desk | SQLAlchemy Core + asyncpg hybrid | Bulk insert difference becomes noticeable, analytics gets heavy |
| 50,000+ | Institutional market maker | asyncpg raw SQL (hot path) + Core (analytics) | Every ms counts, ORM is out |
| 500,000+ | HFT | In-memory (KDB+, custom engine) | DB isn't even in the hot path |

### By Trade Volume ($/Currency)

| Daily Volume | Risk Level | Method Impact |
|---|---|---|
| < $100K | Low | Tool choice barely matters. ORM is fine. Developer speed is the priority. |
| $100K – $5M | Medium | Idempotent writes mandatory. SQLAlchemy Core + unique constraints. Add an audit trail (append-only table). |
| $5M – $50M | High | Raw parameterized SQL + atomic transactions. DB-side constraints must tighten. Event logging mandatory. |
| $50M+ | Critical | Every layer optimized separately. Raw SQL or in-memory on hot path. Full audit trail. SPs can be considered for the accounting layer. Regulatory compliance mandatory. |

**At $50M+ daily volume, control mechanisms matter more than tool choice:** Ledger tables become mandatory, immutable accounting is mandatory, end-of-day reconciliation jobs are mandatory, external clearing comparison is required. At this level, the conversation shifts from SQL methods to accounting models and risk controls.

### By Organization Size

| Level | Example | Priority | Recommended Stack |
|---|---|---|---|
| **Solo developer / Side project** | Personal bot, paper trading | Fast development, simplicity | ORM or inline parameterized SQL. Just make it work in a single file. |
| **Small startup (2–5 people)** | Early-stage fintech, robo-advisor | Speed + minimum correctness | SQLAlchemy Core + Alembic migrations. Simple append-only log. |
| **Growing startup (5–20 people)** | Scaling trading platform | Maintainability + performance | Hot path: asyncpg raw SQL. Everything else: Core. Admin: ORM. CI/CD + migrations mandatory. |
| **Enterprise (20+ people / bank / broker)** | Bank algo desk, large brokerage | Compliance + auditability + SLA | Layered architecture. Event sourcing (at minimum append-only). SPs possible in the accounting layer. Every query version-controlled. Dedicated DBA team. |
| **HFT / Ultra-low latency** | Prop trading firm, market maker | Nanosecond optimization | No DB in the hot path. In-memory engine (KDB+, custom). SQL only for settlement and reporting. |

### Concurrency Impact

Daily trade count alone doesn't tell the full story — peak concurrent writes matter just as much. 10,000 trades/day is very different if they're spread evenly vs. all arriving in a 5-minute market open window.

| Peak Concurrent Writes | Method |
|---|---|
| < 5 | ORM is fine |
| 5 – 50 | SQLAlchemy Core |
| 50+ | Raw SQL + careful lock strategy |
| 500+ | Queue / partitioning / in-memory |

### Practical Summary: "Where Am I?"

- **< 5,000 trades/day + small team** → Start with ORM or Core, don't overcomplicate. Add idempotent writes, worry about the rest later.
- **5,000–50,000 trades/day + growing team** → Core + asyncpg hybrid. Separate the hot path from analytics. Start an append-only trade log.
- **50,000+ trades/day + enterprise** → Separate tool per layer. Raw SQL hot path, Core analytics, ORM admin, event log audit.
- **HFT** → This article isn't for you.

The critical point: don't over-engineer early. Setting up asyncpg + CQRS + event sourcing for a system doing 200 trades/day is like hunting flies with a shotgun. Add layers as the system grows.

---

## Performance Benchmark Summary

| Metric | asyncpg Raw | SQLAlchemy Core | SQLAlchemy ORM |
|---|---|---|---|
| Single SELECT latency | ~0.35ms | ~0.5ms | ~1.2ms |
| 100K bulk INSERT | ~0.21s | ~0.3s | ~6.9s |
| Complex analytic query | Native SQL | Native SQL | Limited / verbose |
| N+1 risk | None | None | High |

**Important perspective:** Single query latency differences (0.35 vs 0.5 vs 1.2ms) are rarely decisive in production. Network latency, index design, lock contention, and disk IO typically dominate over SQL layer overhead. Where the real difference shows: bulk operations (6.9s vs 0.21s) — that's where ORM truly dies.

---

## More Critical Than SQL Choice for Trading DBs: Idempotent Writes

Regardless of which SQL method you use, the most critical concern in trading systems is **idempotent write** guarantees. Brokers (especially IB) sometimes fire duplicate execution events, and reconnections trigger replays. Without protection at the DB write layer, the system will eventually produce double PnL.

**Solution:**
- Unique constraints on broker-specific identifiers like `(perm_id, exec_id)`
- `ON CONFLICT DO NOTHING` or `ON CONFLICT DO UPDATE` upsert patterns
- Application-level idempotency keys

This matters more than the ORM vs Raw SQL debate. Wrong tool + correct idempotency → works. Right tool + no idempotency → data corruption.

---

## Conclusion

Instead of picking a single method for the entire trading system, use the right tool for each layer. Stay close to SQL on the critical path, use ORM for fast admin development, add an append-only event table for audit. But remember: **tool choice is a second-order concern.** The real difference comes from schema design, transaction strategy, and idempotent write guarantees. Wrong tool + right architecture still works — right tool + wrong architecture eventually collapses.
