# Caching — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: Caching
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Caching**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Caching** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Caching)

When auditing an existing codebase for **Caching**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Audit application data access layers for read-through, write-through, or cache-aside design patterns.
- [ ] **Check 2**: Verify cache keys are strictly deterministic, namespaced, and protected against key collision.
- [ ] **Check 3**: Check Time-To-Live (TTL) definitions to prevent stale data retention and cache stampede risks.
- [ ] **Check 4**: Inspect serialization overhead and cache hit/miss ratio telemetry across all cache clusters.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Caching**, follow these mandatory requirements:

1. Adopt cache-aside pattern for general domain entities with explicit TTL enforcement.
2. Implement singleflight/mutex locking around cache misses to mitigate thundering herd problems on popular keys.
3. Compress large cache payloads prior to storage to optimize memory and network throughput.
4. Configure Redis/Memcached cluster replication and automatic eviction policies (LRU/LFU).

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Caching** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Cache Hit Ratio** | > 85% | Ratios below 70% indicate poor key cardinality or sub-optimal TTL tuning. |
| **Cache Read Latency** | < 2ms | In-memory cache reads should execute in low single-digit milliseconds. |
| **Cache Stampede Incidents** | 0 | Thundering herd protection must prevent database lockup on key expiration. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Caching**, evaluate the following trade-offs:

- Cache-Aside (Flexible, application managed) vs. Write-Through / Read-Through (Transparent, higher write latency).
- In-Memory Application Local Cache (Ultra low latency, instance drift) vs. Distributed Cache (Shared state, network overhead).

---

## 5. Actionable Recommendations

### Do's
- DO apply strict TTLs to all cached objects to guarantee bounded data staleness.
- DO implement thundering herd / cache stampede protection on hot keys.

### Don'ts
- DON'T cache unencrypted PII or sensitive authentication tokens in shared, unauthenticated caches.
- DON'T set infinite TTLs without explicit event-driven invalidation hooks.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Edge Caching](edge-caching.md)
- [Cache Invalidation](cache-invalidation.md)
- [CDN](cdn.md)
- [Read Replicas](read-replicas.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
