# Production Incidents — Architecture, Audit & Implementation Guide

> **Category**: Operations & Incident Response
> **Topic**: Production Incidents
> **Scope**: Applicable to all technology stacks, cloud environments, and coding languages.

---

## Executive Summary & Agent Persona Instructions

When acting as an AI engineering agent responsible for **Production Incidents**, your role is to ensure that the software architecture, code implementation, and operational practices adhere strictly to domain-specific enterprise standards.

### Core Directive
Whether initializing a greenfield codebase or auditing an existing codebase, evaluate, design, and implement **Production Incidents** with zero tolerance for unhandled edge cases, performance bottlenecks, security vulnerabilities, or single points of failure.

---

## 1. Codebase Audit Checklist (Production Incidents)

When auditing an existing codebase for **Production Incidents**, perform a systematic inspection using the following verification steps:

- [ ] **Check 1**: Audit team escalation paths, runbooks, and on-call paging schedules for Production Incidents.
- [ ] **Check 2**: Verify automated paging alerts trigger instantly upon breach of key SLO thresholds.
- [ ] **Check 3**: Confirm post-incident review procedures generate actionable blameless postmortems.
- [ ] **Check 4**: Ensure access permissions and break-glass tooling are ready for responders during Production Incidents.

---

## 2. Greenfield Implementation Instructions

When writing new code or configuring infrastructure for **Production Incidents**, follow these mandatory requirements:

1. Establish clear severity levels, responder roles (Incident Commander, Tech Lead), and communication channels.
2. Configure automated alert routing and incident dashboard integrations for Production Incidents.
3. Draft standard operating procedures (SOPs) and remediation runbooks for high-probability failure modes.
4. Institute blameless postmortem templates and tracking for action items.

---

## 3. Key Success Metrics & KPIs

Evaluate the health and effectiveness of **Production Incidents** using these quantitative metrics:

| Metric Name | Target Benchmark | Significance / Action Trigger |
| :--- | :--- | :--- |
| **Mean Time to Detect (MTTD)** | < 5 Minutes | Speed at which monitoring flags an active operational issue. |
| **Mean Time to Acknowledge (MTTA)** | < 15 Minutes | Time taken by on-call engineer to acknowledge P1 alerts. |
| **Mean Time to Resolve (MTTR)** | < 30 Minutes | Total duration from detection to full operational restoration. |

---

## 4. Architectural Trade-offs & Decision Framework

When making architectural choices regarding **Production Incidents**, evaluate the following trade-offs:

- Alert Sensitivity (Risk of Alert Fatigue) vs. Fast Incident Detection.
- Rapid Emergency Mitigation vs. Deep Root Cause Investigation during Outages.

---

## 5. Actionable Recommendations

### Do's
- DO maintain updated, tested runbooks for high-priority Production Incidents workflows.
- DO conduct blameless postmortems focused on systemic architectural fixes.

### Don'ts
- DON'T ignore noisy or false-positive alerts; fix or silence them immediately.
- DON'T assign individual blame during incident reviews.

---

## 6. Internal References & Cross-Links

To ensure complete architectural coverage, cross-reference this document with the following related topics:

- [Production Incidents](production-incidents.md)
- [On-call](on-call.md)
- [Postmortems](postmortems.md)
- [SLOs](slos.md)

---
*This document is part of the Architectural Prompt Knowledgebase. Always refer to `AGENTS.md` for the full index of topics.*
