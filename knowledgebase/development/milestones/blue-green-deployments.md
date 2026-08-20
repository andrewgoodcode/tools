# Blue-Green Deployments — Architecture, Audit & Implementation Guide

> **Category**: Deployment, Infrastructure & CI/CD
> **Topic**: Blue-Green Deployments
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Blue-Green Deployments**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Blue-Green Deployments** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Blue-Green Deployments)

When auditing an existing codebase for **Blue-Green Deployments**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect system configurations, resource limits, and dependency topologies for Blue-Green Deployments.
- [ ] **Check 2**: Verify error handling, timeout bounds, and graceful degradation paths during Blue-Green Deployments failure modes.
- [ ] **Check 3**: Confirm telemetry emissions (logs, metrics, distributed traces) reflect runtime state of Blue-Green Deployments.
- [ ] **Check 4**: Audit scalability limits, lock contention, and failure domain isolation for Blue-Green Deployments.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Blue-Green Deployments**, follow these mandatory requirements:

1. Design modular, decoupled abstractions for Blue-Green Deployments with explicit configuration boundaries.
2. Implement defensive timeout bounds, circuit breaking, and retry strategies for Blue-Green Deployments.
3. Export structured JSON logs, Prometheus metrics, and OpenTelemetry trace contexts for Blue-Green Deployments.
4. Automate integration and chaos/fault-injection tests validating Blue-Green Deployments under heavy load.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Blue-Green Deployments** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Blue-Green Deployments P99 Latency Impact** | < 5ms | Subsystem should maintain strict, predictable latency bounds. |
| **Blue-Green Deployments Error Rate** | < 0.01% | Unhandled exceptions must trigger immediate automated alerts. |
| **Operational Uptime** | 99.99% | High availability matching core application SLA targets. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Blue-Green Deployments**, evaluate the following trade-offs:

- Implementation Simplicity vs. High System Scalability & Fault Tolerance for Blue-Green Deployments.
- Strict In-Process Execution vs. Distributed Service Network Overhead.

---

## 5. Actionable Recommendations

### Do's
- DO externalize all operational parameters governing Blue-Green Deployments into environment variables.
- DO test failure recovery paths under simulated network partitions or resource exhaustion.

### Don'ts
- DON'T hardcode timeouts, limits, or endpoint URLs for Blue-Green Deployments in application code.
- DON'T allow failures in Blue-Green Deployments to crash primary caller application threads without fallbacks.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Observability](observability.md)
- [Metrics](metrics.md)
- [SLOs](slos.md)
- [Circuit Breakers](circuit-breakers.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
