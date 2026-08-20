# Network Partitions — Architecture, Audit & Implementation Guide

> **Category**: Resiliency & Reliability
> **Topic**: Network Partitions
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Network Partitions**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Network Partitions** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Network Partitions)

When auditing an existing codebase for **Network Partitions**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect system configurations, resource limits, and dependency topologies for Network Partitions.
- [ ] **Check 2**: Verify error handling, timeout bounds, and graceful degradation paths during Network Partitions failure modes.
- [ ] **Check 3**: Confirm telemetry emissions (logs, metrics, distributed traces) reflect runtime state of Network Partitions.
- [ ] **Check 4**: Audit scalability limits, lock contention, and failure domain isolation for Network Partitions.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Network Partitions**, follow these mandatory requirements:

1. Design modular, decoupled abstractions for Network Partitions with explicit configuration boundaries.
2. Implement defensive timeout bounds, circuit breaking, and retry strategies for Network Partitions.
3. Export structured JSON logs, Prometheus metrics, and OpenTelemetry trace contexts for Network Partitions.
4. Automate integration and chaos/fault-injection tests validating Network Partitions under heavy load.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Network Partitions** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Network Partitions P99 Latency Impact** | < 5ms | Subsystem should maintain strict, predictable latency bounds. |
| **Network Partitions Error Rate** | < 0.01% | Unhandled exceptions must trigger immediate automated alerts. |
| **Operational Uptime** | 99.99% | High availability matching core application SLA targets. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Network Partitions**, evaluate the following trade-offs:

- Implementation Simplicity vs. High System Scalability & Fault Tolerance for Network Partitions.
- Strict In-Process Execution vs. Distributed Service Network Overhead.

---

## 5. Actionable Recommendations

### Do's
- DO externalize all operational parameters governing Network Partitions into environment variables.
- DO test failure recovery paths under simulated network partitions or resource exhaustion.

### Don'ts
- DON'T hardcode timeouts, limits, or endpoint URLs for Network Partitions in application code.
- DON'T allow failures in Network Partitions to crash primary caller application threads without fallbacks.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Observability](observability.md)
- [Metrics](metrics.md)
- [SLOs](slos.md)
- [Circuit Breakers](circuit-breakers.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
