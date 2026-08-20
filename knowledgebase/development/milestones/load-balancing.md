# Load Balancing — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: Load Balancing
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Load Balancing**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Load Balancing** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Load Balancing)

When auditing an existing codebase for **Load Balancing**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect load balancer routing algorithms (Round Robin, Least Connections, IP Hash) across proxy tiers.
- [ ] **Check 2**: Verify health check interval, timeout, and consecutive failure thresholds configured for upstream pools.
- [ ] **Check 3**: Confirm connection draining / graceful shutdown settings allow active in-flight requests to complete during deployments.
- [ ] **Check 4**: Audit TLS termination, HTTP header forwarding (X-Forwarded-For, X-Forwarded-Proto), and proxy protocol support.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Load Balancing**, follow these mandatory requirements:

1. Deploy redundant Layer 4 (TCP/UDP) or Layer 7 (HTTP/gRPC) load balancers across multiple availability zones.
2. Configure active and passive health checks with fast failure detection and automatic node removal.
3. Enable cross-zone load balancing to ensure uniform request distribution across all backend nodes.
4. Enforce connection draining timeouts matching the longest allowed HTTP endpoint execution time.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Load Balancing** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Unhealthy Host Ratio** | 0% | Any sustained unhealthy instances trigger automated replacement and alerts. |
| **Load Distribution Variance** | < 5% | Imbalance across target instances signals sticky session or long-connection skew. |
| **Load Balancer P99 Overhead** | < 1ms | Proxy layer forwarding time must introduce near-zero latency penalty. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Load Balancing**, evaluate the following trade-offs:

- Layer 4 Load Balancing (High packet throughput, no HTTP inspection) vs. Layer 7 Load Balancing (Rich HTTP routing, higher CPU cost).
- Least Connections Algorithm (Best for variable processing times) vs. Round Robin (Simple, ideal for uniform workloads).

---

## 5. Actionable Recommendations

### Do's
- DO configure connection draining to allow active requests to finish during target deregistration.
- DO validate upstream host health via dedicated, lightweight `/healthz` endpoints.

### Don'ts
- DON'T rely on sticky sessions (session affinity) unless legacy architecture strictly prevents stateless operations.
- DON'T expose load balancer administrative interfaces or debug ports to the public internet.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Reverse Proxies](reverse-proxies.md)
- [Health Checks](health-checks.md)
- [Horizontal Scaling](horizontal-scaling.md)
- [DNS](dns.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
