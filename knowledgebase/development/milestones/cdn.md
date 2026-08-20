# CDN — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: CDN
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **CDN**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **CDN** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (CDN)

When auditing an existing codebase for **CDN**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Audit Cache-Control headers (`public`, `private`, `max-age`, `s-maxage`, `stale-while-revalidate`) across static assets and API endpoints.
- [ ] **Check 2**: Verify origin shield configurations to prevent traffic spikes from hitting origin infrastructure directly during cache purges.
- [ ] **Check 3**: Confirm CDN edge security policies (WAF rules, TLS termination, geo-blocking) are synchronized with origin requirements.
- [ ] **Check 4**: Inspect hit/miss ratios, egress costs, and byte transfer metrics across global edge POPs.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **CDN**, follow these mandatory requirements:

1. Configure global Content Delivery Network (CDN) edge distributions with explicit origin shield layers.
2. Set explicit `s-maxage` HTTP response headers for public static assets and immutable media files.
3. Deploy edge worker scripts for lightweight request routing, A/B testing, or header enrichment.
4. Automate cache purge calls via CI/CD pipelines upon new frontend production deployment releases.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **CDN** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Global CDN Cache Hit Ratio** | > 90% | High hit ratios preserve origin compute capacity and reduce cloud egress costs. |
| **Time to First Byte (TTFB)** | < 50ms at Edge | Edge-served content should deliver low latency globally. |
| **Origin Offload Ratio** | > 95% | Percentage of total client bandwidth handled entirely by CDN POPs. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **CDN**, evaluate the following trade-offs:

- Aggressive Static TTL Caching (Lower origin load) vs. Instant Content Freshness (Higher purge complexity).
- Edge Worker Computing (Flexibility at edge) vs. Origin Server Processing (Centralized application logic).

---

## 5. Actionable Recommendations

### Do's
- DO use content hashing / cache busting (e.g. `main.a8b3f.js`) for static frontend bundle assets.
- DO enable HTTP/2 and HTTP/3 multiplexing at the CDN edge POP layer.

### Don'ts
- DON'T return `Cache-Control: public` on responses containing user-specific PII or authorization cookies.
- DON'T bypass CDN caching for static media assets due to missing or misconfigured HTTP response headers.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Edge Caching](edge-caching.md)
- [Cache Invalidation](cache-invalidation.md)
- [WAF](waf.md)
- [DDoS Protection](ddos-protection.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
