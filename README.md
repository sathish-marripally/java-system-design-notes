# Java System Design Notes

A curated, practical reference on **designing large-scale, distributed backend systems** — the patterns, trade-offs, and decisions I apply as a Lead Software Engineer building cloud-native Java platforms.

> 📌 Documentation-only repo — no build required. Great starting point for anyone preparing for system design interviews or leveling up on distributed systems.

## 📚 Contents

### 1. Distributed Systems Fundamentals
- **CAP theorem** — consistency vs availability trade-offs and when each matters
- **Eventual consistency** and how to reason about it
- **Idempotency** and exactly-once vs at-least-once delivery

### 2. Architecture Patterns
- **Microservices** — service boundaries, database-per-service, API contracts
- **Event-Driven Architecture** — pub/sub, event sourcing, choreography vs orchestration
- **CQRS** — separating reads and writes for scale
- **SAGA pattern** — managing distributed transactions without 2PC

### 3. Scalability & Reliability
- **Horizontal scaling** and stateless service design
- **Load balancing** strategies (round-robin, least-connections, consistent hashing)
- **Circuit breakers & bulkheads** (Resilience4j) for fault isolation
- **Rate limiting** — token bucket vs leaky bucket
- **Caching** — cache-aside, write-through, TTLs, and cache invalidation

### 4. Data
- **Relational vs NoSQL** — choosing the right store
- **Database partitioning / sharding** and replication
- **Indexing** basics and query performance

### 5. Messaging
- **Apache Kafka** — partitions, consumer groups, ordering guarantees, back-pressure
- **Dead-letter queues** and retry strategies

### 6. Observability & Operations
- **The three pillars**: metrics, logs, traces
- **SLO / SLI / error budgets**
- **Incident response** and runbooks

## 🧮 Worked Examples

Each folder contains a short design write-up with a diagram and trade-off analysis:
- `examples/url-shortener/` — design a URL shortener (hashing, storage, scale)
- `examples/rate-limiter/` — distributed rate limiter design
- `examples/notification-system/` — fan-out messaging at scale

## 🎯 Who This Is For

- Engineers preparing for **system design interviews**
- Developers moving from mid-level to **senior/lead** scope
- Anyone wanting a concise, opinionated distributed-systems reference

---
*Maintained by [Sathish Marripally](https://linkedin.com/in/sathish-marripally) — Lead Software Engineer with 9+ years building distributed Java systems for Fortune 500 enterprises.*
