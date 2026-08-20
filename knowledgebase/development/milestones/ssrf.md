# SSRF — Architecture, Audit & Implementation Guide

> **Category**: Security, Auth & Networking
> **Topic**: SSRF
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **SSRF**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **SSRF** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (SSRF)

When auditing an existing codebase for **SSRF**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Inspect code patterns for unvalidated inputs, permission bypasses, or insecure defaults concerning SSRF.
- [ ] **Check 2**: Verify automated SAST/DAST scanner coverage specifically targeting SSRF vulnerabilities.
- [ ] **Check 3**: Confirm cryptographic algorithms, key lengths, or header directives for SSRF comply with current security baselines.
- [ ] **Check 4**: Audit access logs and audit trails to ensure unauthorized access attempts involving SSRF are flagged.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **SSRF**, follow these mandatory requirements:

1. Enforce strict input validation, least-privilege boundaries, and secure default configurations for SSRF.
2. Integrate security middleware and automated static analysis rules into CI/CD build pipelines.
3. Implement automated key/token rotation and secure storage for credentials related to SSRF.
4. Establish real-time security telemetry and automated incident response triggers for SSRF anomalies.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **SSRF** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Critical SSRF Exploits** | 0 | Zero tolerance for unmitigated security vulnerabilities in production. |
| **Security Compliance Scan Coverage** | 100% | Every commit must pass automated checks for SSRF. |
| **Remediation Time SLA** | < 24 Hours | Maximum window to deploy security fixes for SSRF. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **SSRF**, evaluate the following trade-offs:

- Strict Security Enforcements & Defense-in-Depth vs. System Latency and Developer Friction.
- Automated Policy Enforcement vs. Legacy Compatibility Requirements.

---

## 5. Actionable Recommendations

### Do's
- DO enforce strict least-privilege boundaries and context-aware sanitization for SSRF.
- DO validate all security configurations continuously in automated CI/CD pipelines.

### Don'ts
- DON'T hardcode secrets or bypass security controls for developer convenience.
- DON'T rely on client-side security checks alone without server-side validation.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [IAM](iam.md)
- [Secrets Management](secrets-management.md)
- [TLS](tls.md)
- [WAF](waf.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
