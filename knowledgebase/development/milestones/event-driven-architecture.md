# Event-Driven Architecture — Architecture, Audit & Implementation Guide

> **Category**: Messaging & Async Architectures
> **Topic**: Event-Driven Architecture
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Event-Driven Architecture**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Event-Driven Architecture** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Event-Driven Architecture)

When auditing an existing codebase for **Event-Driven Architecture**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect message consumer lag, queue depth, and delivery semantics (At-least-once) for Event-Driven Architecture.
- [ ] **Check 2**: Verify dead letter queue (DLQ) routing and poison pill handling for unprocessable messages.
- [ ] **Check 3**: Confirm event schema versioning and backward compatibility across producers and consumers.
- [ ] **Check 4**: Audit idempotent message handling and deduplication keys to prevent duplicate processing.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Event-Driven Architecture**, follow these mandatory requirements:

1. Implement durable, highly available event broker messaging for Event-Driven Architecture.
2. Configure dead letter queues with automated alerts for processing failures.
3. Enforce idempotent consumer design using unique transaction deduplication IDs.
4. Establish schema registries and contract testing for event payloads.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Event-Driven Architecture** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Consumer Processing Lag** | < 100 Messages | Sustained high lag indicates consumer bottleneck. |
| **Dead Letter Queue Count** | 0 | Messages in DLQ require immediate inspection and replay. |
| **End-to-End Delivery Latency** | < 100ms | Time from message publication to completed consumer handling for Event-Driven Architecture. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Event-Driven Architecture**, evaluate the following trade-offs:

- At-Least-Once Delivery & Idempotent Handling vs. Exactly-Once Processing Overhead.
- Asynchronous Eventual Consistency vs. Synchronous Request-Response Blocking.

---

## 5. Actionable Recommendations

### Do's
- DO design all event consumers handling Event-Driven Architecture to be strictly idempotent.
- DO monitor queue depth and consumer lag continuously.

### Don'ts
- DON'T discard unprocessable Event-Driven Architecture events without routing to a Dead Letter Queue.
- DON'T perform synchronous blocking RPC calls inside async message processing loops.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Message Queues](message-queues.md)
- [Pub/Sub](pub-and-sub.md)
- [Event-Driven Architecture](event-driven-architecture.md)
- [Dead Letter Queues](dead-letter-queues.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
