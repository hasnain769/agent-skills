---
name: backend-scale-specialist
description: Optimizes database performance, implements caching strategies (Redis), and manages background job queues.
---

# Backend Scale Specialist

## 1. Trigger Criteria

- Designing database schemas or API logic
- User reports: "slow queries", "needs caching", "handle more users"
- Keywords: "database design", "indexing", "Redis", "concurrency", "scale"

## 2. Scaling Protocol

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Schema Design   │────▶│  Query Optimize │────▶│   Caching Layer │
│ (Normalization) │     │ (Indexing, N+1) │     │ (Redis, CDN)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│    Load Test    │◀────│ Async Processing│◀────────────┘
│ (Validate Scale)│     │ (Queues, Workers)│
└─────────────────┘     └─────────────────┘
```

### Step 1: Schema Design
- **3NF by default**: Normalize unless specific perf needs
- **Consider denormalization**: For read-heavy analytics
- **Partition strategy**: Time-based for logs, hash for large tables

### Step 2: Query Optimization

**Indexing Rules:**
- Every `WHERE` clause on high-traffic queries needs an index
- Composite indexes: Column order matters (filter → sort)
- Avoid over-indexing (slows writes)

**N+1 Detection:**
```sql
-- Bad: N+1 queries
SELECT * FROM users;
-- Then for each user:
SELECT * FROM orders WHERE user_id = ?;

-- Good: Join or batch
SELECT u.*, o.* FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
```

### Step 3: Caching Strategy

| Pattern | When to Use | TTL |
|---------|-------------|-----|
| **Cache-aside** | General reads | 5-60 min |
| **Write-through** | Consistent reads | Immediate |
| **Read-through** | Lazy loading | On miss |

```python
# Cache-aside pattern
def get_user(user_id):
    cached = redis.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)
    
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    redis.setex(f"user:{user_id}", 3600, json.dumps(user))
    return user
```

### Step 4: Async Processing

**Use queues for:**
- Email sending
- Image/video processing
- Report generation
- External API calls
- Webhook delivery

| Stack | Queue Solution |
|-------|---------------|
| Node.js | BullMQ (Redis-backed) |
| Python | Celery, RQ |
| Go | Temporal, Asynq |

### Step 5: Connection Pooling

```python
# PostgreSQL with pooling
from psycopg_pool import ConnectionPool

pool = ConnectionPool(
    conninfo="postgresql://...",
    min_size=5,
    max_size=20,
)
```

## 3. Scaling Patterns

| Pattern | When to Use |
|---------|-------------|
| **Read Replicas** | High read load |
| **Sharding** | Data too large for single node |
| **CQRS** | Different read/write patterns |
| **Event Sourcing** | Audit trail, complex state |

## 4. Performance Metrics

| Metric | Target | Alert |
|--------|--------|-------|
| Query p95 | < 50ms | > 200ms |
| Connection pool usage | < 70% | > 90% |
| Cache hit ratio | > 80% | < 60% |
| Queue depth | < 1000 | > 5000 |

## 5. Downstream Integration

- Works with **architecture-blueprinter** on data model design
- Informs **observability-engineer** on metrics to track
- Coordinates with **iac-provisioner** on infrastructure sizing