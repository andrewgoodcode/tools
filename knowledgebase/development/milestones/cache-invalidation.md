# Cache Invalidation — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: Cache Invalidation
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Cache Invalidation**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Cache Invalidation** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Cache Invalidation)

When auditing an existing codebase for **Cache Invalidation**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect application write paths for explicit cache deletion/eviction triggers following state updates.
- [ ] **Check 2**: Verify event-driven invalidation workflows (e.g. Pub/Sub messages triggering Redis key purges).
- [ ] **Check 3**: Check for race conditions where stale data is re-cached after an invalidation message is processed.
- [ ] **Check 4**: Audit cache purge API rate limits and execution latencies across CDN edge networks.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Cache Invalidation**, follow these mandatory requirements:

1. Implement surrogate key / cache tag based invalidation for relational dynamic entities.
2. Publish domain state change events to messaging buses to trigger asynchronous distributed cache purges.
3. Enforce short fallback TTLs alongside event-driven purges to guarantee eventual consistency.
4. Use dual-write lock patterns or delay-delete strategies to prevent stale reads from re-populating caches during race conditions.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Cache Invalidation** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Invalidation Propagation Delay** | < 500ms | Time required for a state update to purge stale cache entries across all POPs. |
| **Stale Read Window** | < 1s | Duration during which clients might receive outdated cached state. |
| **Cache Purge Error Rate** | 0% | Failed purge requests trigger immediate alert and automatic retry. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Cache Invalidation**, evaluate the following trade-offs:

- Event-Driven Instant Invalidation (Complex message wiring, near-zero stale window) vs. TTL Eviction (Simple, bounded staleness).
- Global Purge All / Wildcard Flush (Simple, severe origin stampede risk) vs. Selective Key Invalidation (Precise, complex tracking).

---

## 5. Actionable Recommendations

### Do's
- DO invalidate cache entries immediately upon successful database write/commit transactions.
- DO use versioned cache keys (e.g. `user:123:v2`) for instant zero-downtime schema migrations.

### Don'ts
- DON'T perform wild-card global cache flushes in production during peak traffic hours.
- DON'T assume cache invalidation messages will never be delayed or dropped by event buses.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Caching](caching.md)
- [Edge Caching](edge-caching.md)
- [CDN](cdn.md)
- [Event-Driven Architecture](event-driven-architecture.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
