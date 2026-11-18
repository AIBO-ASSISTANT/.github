# ADR 0001: Unified MongoDB Persistence and Elimination of Postgres

## Status

Accepted

## Context

In early architectural prototypes, the system explored a hybrid database model utilizing PostgreSQL for structured relational project/task management and MongoDB for semi-structured document storage and conversation history. 

This hybrid architecture introduced significant operational friction:
1. Distributed transaction complexity across two distinct database engines without two-phase commit support.
2. Divergent ORM/ODM codebases (TypeORM/Prisma alongside Mongoose), doubling dependency overhead and schema drift.
3. Increased deployment footprint and operational maintenance burden (maintaining both Postgres and MongoDB instances).

## Decision

We decided to consolidate all application persistence exclusively into **MongoDB 6+ (configured as Replica Set `rs0`)**, managed through **Mongoose 9.6** within `AIBO-BACKEND`:
1. Users, Sessions, Tasks, Schedules, Projects, Columns, Notifications, and Durable State records are stored in MongoDB.
2. Multi-document ACID transactions (`session.withTransaction()`) are utilized for atomic state transitions (such as claiming confirmation records or deleting projects with cascading column/task soft-deletions).
3. Redis 7 is retained strictly as an in-memory high-throughput cache for BullMQ queues and token-bucket rate limiters.
4. `AIBO-ENGINE-V1.0` remains completely database-agnostic with zero direct database connection credentials.

## Consequences

### Positive
- Single database technology to deploy, monitor, backup, and scale.
- Native multi-document transactions ensure ACID guarantees for high-risk operations.
- Clean document modeling for nested entities (such as user preferences and metadata).
- `AIBO-BACKEND` acts as the single authoritative persistence boundary.

### Negative / Tradeoffs
- Relational joins across collections must be managed through Mongoose population or aggregation pipelines.
- Replica set configuration (`rs0`) is required even in local environments to support transactions.
