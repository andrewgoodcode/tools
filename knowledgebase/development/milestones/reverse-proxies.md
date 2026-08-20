# Reverse Proxies — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: Reverse Proxies
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Reverse Proxies**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Reverse Proxies** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Reverse Proxies)

When auditing an existing codebase for **Reverse Proxies**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect proxy configuration files (e.g. NGINX, Envoy, HAProxy) for buffer sizes, connection limits, and timeouts.
- [ ] **Check 2**: Verify HTTP header sanitization rules strip internal headers before returning responses to external clients.
- [ ] **Check 3**: Confirm TLS protocol configurations enforce modern ciphers (TLS 1.2/1.3) and HSTS headers.
- [ ] **Check 4**: Audit access logs for structured JSON output including trace IDs, request duration, and upstream response times.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Reverse Proxies**, follow these mandatory requirements:

1. Implement high-performance reverse proxy routing with upstream keep-alive connection pooling.
2. Configure response compression (Gzip/Brotli) for text-based asset types.
3. Enforce strict request body size limits (`client_max_body_size`) to prevent buffer overflow or memory exhaustion attacks.
4. Deploy automated certificate management (ACME / Let's Encrypt / Cert-Manager) with zero-downtime rotation.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Reverse Proxies** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Proxy Upstream Latency Tax** | < 2ms | Proxy processing time must remain negligible. |
| **5xx Gateway Error Rate** | < 0.001% | Elevated proxy 502/504 status codes signal upstream pool failures. |
| **TLS Handshake Time** | < 20ms | TLS session resumption and OCSP stapling must optimize connection setup. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Reverse Proxies**, evaluate the following trade-offs:

- Static Configuration Files (Simple, deterministic) vs. Dynamic Service Discovery Routing (Ideal for microservices).
- SSL/TLS Termination at Proxy (Offloads backend CPU, unencrypted internal mesh) vs. TLS Passthrough / End-to-End Encryption.

---

## 5. Actionable Recommendations

### Do's
- DO sanitize client headers and strictly control forwarded headers (`X-Forwarded-For`, `X-Real-IP`).
- DO configure HTTP keep-alive pools between reverse proxies and upstream services.

### Don'ts
- DON'T run reverse proxy processes as the root user in production environments.
- DON'T leave default administrative dashboards or status endpoints unauthenticated.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Load Balancing](load-balancing.md)
- [API Gateways](api-gateways.md)
- [TLS](tls.md)
- [WAF](waf.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
