# DNS — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: DNS
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **DNS**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **DNS** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (DNS)

When auditing an existing codebase for **DNS**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect domain TTL settings across public and internal authoritative DNS record zones.
- [ ] **Check 2**: Verify DNSSEC validation is enabled on public domains to prevent DNS spoofing and cache poisoning.
- [ ] **Check 3**: Confirm geo-steering, latency-based routing, and automated failover record health checks are functioning.
- [ ] **Check 4**: Audit secondary/redundant authoritative DNS provider configurations for dual-provider fault tolerance.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **DNS**, follow these mandatory requirements:

1. Configure low TTLs (e.g. 60s - 300s) on active traffic routing endpoints to allow rapid IP failover.
2. Implement dual authoritative DNS providers to protect against primary DNS provider DDoS outages.
3. Set up geo-proximity and latency-based routing policies to steer clients to the nearest regional cluster.
4. Deploy internal split-horizon DNS inside private cloud networks for secure microservice resolution.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **DNS** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **DNS Lookup Latency** | < 20ms | Global recursive resolver query duration. |
| **Authoritative DNS Uptime** | 99.999% | DNS resolution availability across edge networks. |
| **DNS Failover Propagation Time** | < 2 * TTL | Time taken for traffic to shift to healthy endpoints upon node failure. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **DNS**, evaluate the following trade-offs:

- Short TTLs (Fast failover, higher DNS query volume/cost) vs. Long TTLs (High client caching, slow outage recovery).
- Anycast Global DNS Routing (Resilient, uniform IP) vs. Geo-DNS Steering (Optimized regional latency).

---

## 5. Actionable Recommendations

### Do's
- DO enable DNSSEC signing on public zone records.
- DO automate DNS health check routing to automatically remove unresponsive IP endpoints.

### Don'ts
- DON'T set long TTLs (e.g. 86400s) on endpoints undergoing active migration or frequent failover testing.
- DON'T rely on a single DNS provider without fallback secondary NS authority for critical domains.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Load Balancing](load-balancing.md)
- [Failover](failover.md)
- [CDN](cdn.md)
- [Service Discovery](service-discovery.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
