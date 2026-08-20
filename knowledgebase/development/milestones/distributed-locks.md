# Distributed Locks — Architecture, Audit & Implementation Guide

> **Category**: Distributed Systems Core & Concurrency
> **Topic**: Distributed Locks
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Distributed Locks**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Distributed Locks** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Distributed Locks)

When auditing an existing codebase for **Distributed Locks**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect system configurations, resource limits, and dependency topologies for Distributed Locks.
- [ ] **Check 2**: Verify error handling, timeout bounds, and graceful degradation paths during Distributed Locks failure modes.
- [ ] **Check 3**: Confirm telemetry emissions (logs, metrics, distributed traces) reflect runtime state of Distributed Locks.
- [ ] **Check 4**: Audit scalability limits, lock contention, and failure domain isolation for Distributed Locks.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Distributed Locks**, follow these mandatory requirements:

1. Design modular, decoupled abstractions for Distributed Locks with explicit configuration boundaries.
2. Implement defensive timeout bounds, circuit breaking, and retry strategies for Distributed Locks.
3. Export structured JSON logs, Prometheus metrics, and OpenTelemetry trace contexts for Distributed Locks.
4. Automate integration and chaos/fault-injection tests validating Distributed Locks under heavy load.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Distributed Locks** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Distributed Locks P99 Latency Impact** | < 5ms | Subsystem should maintain strict, predictable latency bounds. |
| **Distributed Locks Error Rate** | < 0.01% | Unhandled exceptions must trigger immediate automated alerts. |
| **Operational Uptime** | 99.99% | High availability matching core application SLA targets. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Distributed Locks**, evaluate the following trade-offs:

- Implementation Simplicity vs. High System Scalability & Fault Tolerance for Distributed Locks.
- Strict In-Process Execution vs. Distributed Service Network Overhead.

---

## 5. Actionable Recommendations

### Do's
- DO externalize all operational parameters governing Distributed Locks into environment variables.
- DO test failure recovery paths under simulated network partitions or resource exhaustion.

### Don'ts
- DON'T hardcode timeouts, limits, or endpoint URLs for Distributed Locks in application code.
- DON'T allow failures in Distributed Locks to crash primary caller application threads without fallbacks.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Observability](observability.md)
- [Metrics](metrics.md)
- [SLOs](slos.md)
- [Circuit Breakers](circuit-breakers.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
