# N+1 Queries — Architecture, Audit & Implementation Guide

> **Category**: Databases & Data Storage
> **Topic**: N+1 Queries
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **N+1 Queries**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **N+1 Queries** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (N+1 Queries)

When auditing an existing codebase for **N+1 Queries**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect database query execution plans, slow logs, and schema definitions related to N+1 Queries.
- [ ] **Check 2**: Verify connection pool sizing, lock contention, and transaction isolation levels under concurrent load.
- [ ] **Check 3**: Confirm automated backup, replication, or migration rollback procedures for N+1 Queries are tested.
- [ ] **Check 4**: Audit storage utilization, index bloating, and I/O performance metrics for N+1 Queries.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **N+1 Queries**, follow these mandatory requirements:

1. Design optimized data schemas, indexes, and transactional boundaries for N+1 Queries.
2. Implement connection pooling with health validation, idle timeouts, and graceful pool draining.
3. Enforce backward-compatible schema migration scripts with zero-downtime expand-contract patterns.
4. Configure automated monitoring for query latencies, lock timeouts, and storage thresholds.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **N+1 Queries** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **P99 Query Latency for N+1 Queries** | < 10ms | High query execution times degrade application SLAs. |
| **Database Connection Pool Saturation** | < 70% | Sustained high saturation risks thread starvation. |
| **Migration Rollback Verification** | 100% | Every schema migration must have a tested zero-loss rollback script. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **N+1 Queries**, evaluate the following trade-offs:

- Read Optimization (Indexing / Replicas) vs. Write Latency & Storage Overhead.
- Strict ACID Consistency Guarantees vs. Horizontal Scale & Availability.

---

## 5. Actionable Recommendations

### Do's
- DO test execution plans (`EXPLAIN`) on realistic dataset sizes before deploying schema changes.
- DO wrap database updates in explicit, short-lived transactional blocks.

### Don'ts
- DON'T execute unindexed wildcard queries against large production tables.
- DON'T perform blocking schema changes without evaluating lock contention risks.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Query Optimization](query-optimization.md)
- [Database Indexing](database-indexing.md)
- [Connection Pooling](connection-pooling.md)
- [Read Replicas](read-replicas.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
