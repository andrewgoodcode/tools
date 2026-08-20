# Edge Caching — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: Edge Caching
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Edge Caching**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Edge Caching** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Edge Caching)

When auditing an existing codebase for **Edge Caching**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect edge worker cache key construction rules (including query parameters, headers, user-agent variants).
- [ ] **Check 2**: Verify stale-while-revalidate policies are configured to serve cached content while revalidating origin in background.
- [ ] **Check 3**: Audit edge cache eviction policies, storage limits, and regional POP synchronization mechanisms.
- [ ] **Check 4**: Check for inadvertent edge caching of dynamic or personalized user session data.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Edge Caching**, follow these mandatory requirements:

1. Implement edge caching policies using custom edge runtime scripts (e.g. Cloudflare Workers, AWS CloudFront Functions).
2. Configure `stale-while-revalidate` and `stale-if-error` directives to maintain uptime during origin outages.
3. Vary cache keys strictly on relevant headers (e.g. Accept-Encoding) to avoid cache fragmentation.
4. Integrate tag-based cache purging (Surrogate-Keys / Cache-Tags) for precise event-driven invalidation.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Edge Caching** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Edge Cache Hit Ratio** | > 85% | Measures efficiency of edge POP content caching. |
| **Edge Execution Overhead** | < 1ms | Time added by edge worker script execution before cache lookup. |
| **Stale Content Revalidation Time** | < 200ms | Background revalidation latency to refresh origin content. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Edge Caching**, evaluate the following trade-offs:

- Edge Tag-Based Invalidation (Precise purge, higher header overhead) vs. Time-Based TTL Eviction (Simple, stale window).
- Dynamic Edge SSR / Personalization (Low latency, high edge compute cost) vs. Static Asset Edge Caching.

---

## 5. Actionable Recommendations

### Do's
- DO utilize Cache-Tags or Surrogate-Keys to group related dynamic content for bulk invalidation.
- DO configure `stale-if-error` to serve cached responses when the origin backend is unreachable.

### Don'ts
- DON'T vary edge cache keys on high-cardinality headers like User-Agent or random tracking cookies.
- DON'T store unencrypted sensitive personal user data in edge key-value stores.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [CDN](cdn.md)
- [Cache Invalidation](cache-invalidation.md)
- [Reverse Proxies](reverse-proxies.md)
- [Latency](latency.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
