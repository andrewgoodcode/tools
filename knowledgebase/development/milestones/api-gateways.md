# API Gateways — Architecture, Audit & Implementation Guide

> **Category**: Traffic Management & Edge
> **Topic**: API Gateways
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **API Gateways**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **API Gateways** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (API Gateways)

When auditing an existing codebase for **API Gateways**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect API Gateway routing rules, consumer authentication policies, and rate limiting filters.
- [ ] **Check 2**: Verify request payload validation rules block malformed JSON/XML schemas before hitting backend microservices.
- [ ] **Check 3**: Confirm authorization token validation (JWT verification, OAuth introspection) executes efficiently at the gateway.
- [ ] **Check 4**: Audit distributed tracing propagation headers (`traceparent`, `b3`) injected at entry point.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **API Gateways**, follow these mandatory requirements:

1. Deploy centralized API Gateway routing handling authentication, rate limiting, and CORS globally.
2. Implement OpenAPI/Swagger schema validation middleware to reject invalid client requests early.
3. Cache JWT public keys locally with automated background rotation to avoid per-request auth service lookups.
4. Configure circuit breaking and retry policies for all upstream microservice route targets.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **API Gateways** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Gateway Latency Overhead** | < 5ms | Total gateway filter chain execution time must stay ultra-low. |
| **Invalid Payload Rejection Rate** | 100% | Malformed or non-conforming API requests blocked prior to backend dispatch. |
| **JWT Validation Cache Hit Rate** | > 99.9% | Public key caching must prevent auth service lookup bottlenecks. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **API Gateways**, evaluate the following trade-offs:

- Centralized Monolithic API Gateway vs. Decentralized Micro-Gateway / Service Mesh Ingress.
- Gateway-Level Response Transformation (Simplifies clients, adds gateway CPU load) vs. Passthrough Proxy Routing.

---

## 5. Actionable Recommendations

### Do's
- DO offload cross-cutting concerns (authentication, CORS, global rate limiting) to the API Gateway.
- DO sanitize and validate request parameters against OpenAPI specifications at the gateway boundary.

### Don'ts
- DON'T implement complex domain business logic inside API gateway custom scripts or plugins.
- DON'T allow clients to communicate directly with internal microservices, bypassing the gateway.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Reverse Proxies](reverse-proxies.md)
- [Rate Limiting](rate-limiting.md)
- [OAuth](oauth.md)
- [JWT Rotation](jwt-rotation.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
