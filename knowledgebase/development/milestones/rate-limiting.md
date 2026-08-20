# Rate Limiting — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: Rate Limiting
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Rate Limiting**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Rate Limiting** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Rate Limiting)

When auditing an existing codebase for **Rate Limiting**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect proxy and service layers for active rate limiting algorithms (Token Bucket, Leaky Bucket, Sliding Window Log).
- [ ] **Check 2**: Verify rate limit counter storage (e.g., Redis) is distributed, highly available, and resilient to race conditions.
- [ ] **Check 3**: Confirm HTTP 429 Too Many Requests status codes return standardized headers (Retry-After, X-RateLimit-Limit, X-RateLimit-Remaining).
- [ ] **Check 4**: Audit rate limit keying strategies to ensure requests are limited by IP, API key, user ID, or tenant context appropriately.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Rate Limiting**, follow these mandatory requirements:

1. Implement sliding window rate limiting at the API Gateway or reverse proxy layer using atomic Redis Lua scripts.
2. Define tier-based quota limits (e.g., Anonymous vs Basic vs Enterprise) configurable via external dynamic configuration.
3. Provide graceful client degradation and return clear Retry-After HTTP header response payloads on throttle limits.
4. Configure real-time monitoring and alerting for rate limit breaches to detect DDoS floods or credential stuffing.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Rate Limiting** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Throttle Rate (HTTP 429 Ratio)** | < 0.1% | High ratios indicate misconfigured quotas or malicious traffic spikes. |
| **Rate Limit Evaluation Latency** | < 1ms | Rate limit checks must add minimal overhead to the request path. |
| **Redis Counter Memory Footprint** | < 500MB | Ensure key TTLs and memory eviction policies prevent Redis OOM. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Rate Limiting**, evaluate the following trade-offs:

- Token Bucket (Burst Support) vs. Leaky Bucket (Smooth Constant Flow Rate).
- Distributed Shared State Storage (Atomic Redis) vs. Local In-Memory Counters (Faster, but susceptible to skew across instances).

---

## 5. Actionable Recommendations

### Do's
- DO use atomic scripts or data structures (e.g. Redis Lua) to avoid concurrency race conditions.
- DO include standardized rate limit headers (X-RateLimit-Limit, X-RateLimit-Remaining, Retry-After) in API responses.

### Don'ts
- DON'T rely solely on IP address for rate limiting, as NAT gateways share IPs across many legitimate users.
- DON'T fail open blindly if rate limiting state stores fail without evaluating security and load risks.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [API Gateways](api-gateways.md)
- [Reverse Proxies](reverse-proxies.md)
- [Backpressure](backpressure.md)
- [DDoS Protection](ddos-protection.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
