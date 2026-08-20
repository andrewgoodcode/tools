# Health Checks — Architecture, Audit & Implementation Guide

> **Category**: Resiliency & Reliability
> **Topic**: Health Checks
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Health Checks**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Health Checks** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Health Checks)

When auditing an existing codebase for **Health Checks**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect system configurations, resource limits, and dependency topologies for Health Checks.
- [ ] **Check 2**: Verify error handling, timeout bounds, and graceful degradation paths during Health Checks failure modes.
- [ ] **Check 3**: Confirm telemetry emissions (logs, metrics, distributed traces) reflect runtime state of Health Checks.
- [ ] **Check 4**: Audit scalability limits, lock contention, and failure domain isolation for Health Checks.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Health Checks**, follow these mandatory requirements:

1. Design modular, decoupled abstractions for Health Checks with explicit configuration boundaries.
2. Implement defensive timeout bounds, circuit breaking, and retry strategies for Health Checks.
3. Export structured JSON logs, Prometheus metrics, and OpenTelemetry trace contexts for Health Checks.
4. Automate integration and chaos/fault-injection tests validating Health Checks under heavy load.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Health Checks** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Health Checks P99 Latency Impact** | < 5ms | Subsystem should maintain strict, predictable latency bounds. |
| **Health Checks Error Rate** | < 0.01% | Unhandled exceptions must trigger immediate automated alerts. |
| **Operational Uptime** | 99.99% | High availability matching core application SLA targets. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Health Checks**, evaluate the following trade-offs:

- Implementation Simplicity vs. High System Scalability & Fault Tolerance for Health Checks.
- Strict In-Process Execution vs. Distributed Service Network Overhead.

---

## 5. Actionable Recommendations

### Do's
- DO externalize all operational parameters governing Health Checks into environment variables.
- DO test failure recovery paths under simulated network partitions or resource exhaustion.

### Don'ts
- DON'T hardcode timeouts, limits, or endpoint URLs for Health Checks in application code.
- DON'T allow failures in Health Checks to crash primary caller application threads without fallbacks.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Observability](observability.md)
- [Metrics](metrics.md)
- [SLOs](slos.md)
- [Circuit Breakers](circuit-breakers.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
