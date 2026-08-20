# Serverless Limits — Architecture, Audit & Implementation Guide

> **Category**: Scaling & Compute Architecture
> **Topic**: Serverless Limits
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Serverless Limits**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Serverless Limits** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Serverless Limits)

When auditing an existing codebase for **Serverless Limits**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect system configurations, resource limits, and dependency topologies for Serverless Limits.
- [ ] **Check 2**: Verify error handling, timeout bounds, and graceful degradation paths during Serverless Limits failure modes.
- [ ] **Check 3**: Confirm telemetry emissions (logs, metrics, distributed traces) reflect runtime state of Serverless Limits.
- [ ] **Check 4**: Audit scalability limits, lock contention, and failure domain isolation for Serverless Limits.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Serverless Limits**, follow these mandatory requirements:

1. Design modular, decoupled abstractions for Serverless Limits with explicit configuration boundaries.
2. Implement defensive timeout bounds, circuit breaking, and retry strategies for Serverless Limits.
3. Export structured JSON logs, Prometheus metrics, and OpenTelemetry trace contexts for Serverless Limits.
4. Automate integration and chaos/fault-injection tests validating Serverless Limits under heavy load.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Serverless Limits** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Serverless Limits P99 Latency Impact** | < 5ms | Subsystem should maintain strict, predictable latency bounds. |
| **Serverless Limits Error Rate** | < 0.01% | Unhandled exceptions must trigger immediate automated alerts. |
| **Operational Uptime** | 99.99% | High availability matching core application SLA targets. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Serverless Limits**, evaluate the following trade-offs:

- Implementation Simplicity vs. High System Scalability & Fault Tolerance for Serverless Limits.
- Strict In-Process Execution vs. Distributed Service Network Overhead.

---

## 5. Actionable Recommendations

### Do's
- DO externalize all operational parameters governing Serverless Limits into environment variables.
- DO test failure recovery paths under simulated network partitions or resource exhaustion.

### Don'ts
- DON'T hardcode timeouts, limits, or endpoint URLs for Serverless Limits in application code.
- DON'T allow failures in Serverless Limits to crash primary caller application threads without fallbacks.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Observability](observability.md)
- [Metrics](metrics.md)
- [SLOs](slos.md)
- [Circuit Breakers](circuit-breakers.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
