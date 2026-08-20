# Architectural Prompt Knowledgebase — AGENTS.md Index

> **Purpose**: This directory contains comprehensive, stack-agnostic prompt documents and architectural reference guides for AI coding agents starting new tasks or auditing existing codebases.

---

## How to Use This Index

AI Coding Agents and Human Engineers should use this index to quickly locate the relevant architectural subject matter for code reviews, system design, bug fixes, or feature implementations. Each linked document provides an exhaustive checklist, implementation guidelines, KPIs, decision frameworks, and actionable recommendations tailored strictly to its domain archetype.

---

## Categories & Topic Index

### Databases & Data Storage

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Database Indexing** | Data storage architecture, query optimization, and schema management for Database Indexing. | [database-indexing.md](database-indexing.md) |
| **Query Optimization** | Data storage architecture, query optimization, and schema management for Query Optimization. | [query-optimization.md](query-optimization.md) |
| **N+1 Queries** | Data storage architecture, query optimization, and schema management for N+1 Queries. | [nplus1-queries.md](nplus1-queries.md) |
| **Connection Pooling** | Data storage architecture, query optimization, and schema management for Connection Pooling. | [connection-pooling.md](connection-pooling.md) |
| **Read Replicas** | Data storage architecture, query optimization, and schema management for Read Replicas. | [read-replicas.md](read-replicas.md) |
| **Sharding** | Data storage architecture, query optimization, and schema management for Sharding. | [sharding.md](sharding.md) |
| **Partitioning** | Data storage architecture, query optimization, and schema management for Partitioning. | [partitioning.md](partitioning.md) |
| **Replication** | Data storage architecture, query optimization, and schema management for Replication. | [replication.md](replication.md) |
| **Database Migrations** | Data storage architecture, query optimization, and schema management for Database Migrations. | [database-migrations.md](database-migrations.md) |
| **Schema Versioning** | Data storage architecture, query optimization, and schema management for Schema Versioning. | [schema-versioning.md](schema-versioning.md) |
| **Backups** | Data storage architecture, query optimization, and schema management for Backups. | [backups.md](backups.md) |

### Deployment, Infrastructure & CI/CD

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **CI/CD** | Architectural best practices, resiliency, and operational controls for CI/CD. | [ci-and-cd.md](ci-and-cd.md) |
| **Docker** | Architectural best practices, resiliency, and operational controls for Docker. | [docker.md](docker.md) |
| **Kubernetes** | Architectural best practices, resiliency, and operational controls for Kubernetes. | [kubernetes.md](kubernetes.md) |
| **Service Discovery** | Architectural best practices, resiliency, and operational controls for Service Discovery. | [service-discovery.md](service-discovery.md) |
| **Feature Flags** | Architectural best practices, resiliency, and operational controls for Feature Flags. | [feature-flags.md](feature-flags.md) |
| **Blue-Green Deployments** | Architectural best practices, resiliency, and operational controls for Blue-Green Deployments. | [blue-green-deployments.md](blue-green-deployments.md) |
| **Canary Releases** | Architectural best practices, resiliency, and operational controls for Canary Releases. | [canary-releases.md](canary-releases.md) |
| **Rolling Deployments** | Architectural best practices, resiliency, and operational controls for Rolling Deployments. | [rolling-deployments.md](rolling-deployments.md) |
| **Rollbacks** | Architectural best practices, resiliency, and operational controls for Rollbacks. | [rollbacks.md](rollbacks.md) |
| **Liveness & Readiness Probes** | Architectural best practices, resiliency, and operational controls for Liveness & Readiness Probes. | [liveness-and-readiness-probes.md](liveness-and-readiness-probes.md) |
| **Infrastructure as Code** | Architectural best practices, resiliency, and operational controls for Infrastructure as Code. | [infrastructure-as-code.md](infrastructure-as-code.md) |
| **Terraform** | Architectural best practices, resiliency, and operational controls for Terraform. | [terraform.md](terraform.md) |
| **Helm Charts** | Architectural best practices, resiliency, and operational controls for Helm Charts. | [helm-charts.md](helm-charts.md) |
| **Build Caching** | Architectural best practices, resiliency, and operational controls for Build Caching. | [build-caching.md](build-caching.md) |
| **Dependency Hell** | Architectural best practices, resiliency, and operational controls for Dependency Hell. | [dependency-hell.md](dependency-hell.md) |

### Distributed Systems Core & Concurrency

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Leader Election** | Architectural best practices, resiliency, and operational controls for Leader Election. | [leader-election.md](leader-election.md) |
| **CAP Theorem** | Architectural best practices, resiliency, and operational controls for CAP Theorem. | [cap-theorem.md](cap-theorem.md) |
| **Eventual Consistency** | Architectural best practices, resiliency, and operational controls for Eventual Consistency. | [eventual-consistency.md](eventual-consistency.md) |
| **Optimistic Locking** | Architectural best practices, resiliency, and operational controls for Optimistic Locking. | [optimistic-locking.md](optimistic-locking.md) |
| **Pessimistic Locking** | Architectural best practices, resiliency, and operational controls for Pessimistic Locking. | [pessimistic-locking.md](pessimistic-locking.md) |
| **Distributed Locks** | Architectural best practices, resiliency, and operational controls for Distributed Locks. | [distributed-locks.md](distributed-locks.md) |
| **Race Conditions** | Architectural best practices, resiliency, and operational controls for Race Conditions. | [race-conditions.md](race-conditions.md) |
| **Deadlocks** | Architectural best practices, resiliency, and operational controls for Deadlocks. | [deadlocks.md](deadlocks.md) |
| **Memory Leaks** | Architectural best practices, resiliency, and operational controls for Memory Leaks. | [memory-leaks.md](memory-leaks.md) |
| **Garbage Collection** | Architectural best practices, resiliency, and operational controls for Garbage Collection. | [garbage-collection.md](garbage-collection.md) |
| **Thread Safety** | Architectural best practices, resiliency, and operational controls for Thread Safety. | [thread-safety.md](thread-safety.md) |

### Messaging & Async Architectures

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Message Queues** | Asynchronous messaging, real-time protocols, and event-driven architecture for Message Queues. | [message-queues.md](message-queues.md) |
| **Pub/Sub** | Asynchronous messaging, real-time protocols, and event-driven architecture for Pub/Sub. | [pub-and-sub.md](pub-and-sub.md) |
| **Event-Driven Architecture** | Asynchronous messaging, real-time protocols, and event-driven architecture for Event-Driven Architecture. | [event-driven-architecture.md](event-driven-architecture.md) |
| **Distributed Transactions** | Asynchronous messaging, real-time protocols, and event-driven architecture for Distributed Transactions. | [distributed-transactions.md](distributed-transactions.md) |
| **Saga Pattern** | Asynchronous messaging, real-time protocols, and event-driven architecture for Saga Pattern. | [saga-pattern.md](saga-pattern.md) |
| **Cron Jobs** | Asynchronous messaging, real-time protocols, and event-driven architecture for Cron Jobs. | [cron-jobs.md](cron-jobs.md) |
| **Webhooks** | Asynchronous messaging, real-time protocols, and event-driven architecture for Webhooks. | [webhooks.md](webhooks.md) |
| **Webhooks** | Asynchronous messaging, real-time protocols, and event-driven architecture for Webhooks. | [webhooks.md](webhooks.md) |

### Operations & Incident Response

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Production Incidents** | Operational response, incident escalation, and systemic reliability for Production Incidents. | [production-incidents.md](production-incidents.md) |
| **On-call** | Operational response, incident escalation, and systemic reliability for On-call. | [on-call.md](on-call.md) |
| **Postmortems** | Operational response, incident escalation, and systemic reliability for Postmortems. | [postmortems.md](postmortems.md) |

### Performance & Telemetry / Observability

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Monitoring** | Architectural best practices, resiliency, and operational controls for Monitoring. | [monitoring.md](monitoring.md) |
| **Logging** | Architectural best practices, resiliency, and operational controls for Logging. | [logging.md](logging.md) |
| **Distributed Tracing** | Architectural best practices, resiliency, and operational controls for Distributed Tracing. | [distributed-tracing.md](distributed-tracing.md) |
| **Metrics** | Architectural best practices, resiliency, and operational controls for Metrics. | [metrics.md](metrics.md) |
| **Alerting** | Architectural best practices, resiliency, and operational controls for Alerting. | [alerting.md](alerting.md) |
| **SLOs** | Architectural best practices, resiliency, and operational controls for SLOs. | [slos.md](slos.md) |
| **SLIs** | Architectural best practices, resiliency, and operational controls for SLIs. | [slis.md](slis.md) |
| **Error Budgets** | Architectural best practices, resiliency, and operational controls for Error Budgets. | [error-budgets.md](error-budgets.md) |
| **Observability** | Architectural best practices, resiliency, and operational controls for Observability. | [observability.md](observability.md) |
| **Latency** | Architectural best practices, resiliency, and operational controls for Latency. | [latency.md](latency.md) |
| **Throughput** | Architectural best practices, resiliency, and operational controls for Throughput. | [throughput.md](throughput.md) |
| **P99 Latency** | Architectural best practices, resiliency, and operational controls for P99 Latency. | [p99-latency.md](p99-latency.md) |
| **Tail Latency** | Architectural best practices, resiliency, and operational controls for Tail Latency. | [tail-latency.md](tail-latency.md) |

### Protocols & API Design

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **TCP vs UDP** | Architectural best practices, resiliency, and operational controls for TCP vs UDP. | [tcp-vs-udp.md](tcp-vs-udp.md) |
| **HTTP/2 & HTTP/3** | Architectural best practices, resiliency, and operational controls for HTTP/2 & HTTP/3. | [http-and-2-and-http-and-3.md](http-and-2-and-http-and-3.md) |
| **gRPC** | Architectural best practices, resiliency, and operational controls for gRPC. | [grpc.md](grpc.md) |
| **API Versioning** | Architectural best practices, resiliency, and operational controls for API Versioning. | [api-versioning.md](api-versioning.md) |
| **Semantic Versioning** | Architectural best practices, resiliency, and operational controls for Semantic Versioning. | [semantic-versioning.md](semantic-versioning.md) |

### Real-time Communication

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **WebSockets** | Asynchronous messaging, real-time protocols, and event-driven architecture for WebSockets. | [websockets.md](websockets.md) |
| **Long Polling** | Asynchronous messaging, real-time protocols, and event-driven architecture for Long Polling. | [long-polling.md](long-polling.md) |
| **Server-Sent Events** | Asynchronous messaging, real-time protocols, and event-driven architecture for Server-Sent Events. | [server-sent-events.md](server-sent-events.md) |

### Resiliency & Reliability

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Circuit Breakers** | Architectural best practices, resiliency, and operational controls for Circuit Breakers. | [circuit-breakers.md](circuit-breakers.md) |
| **Timeouts** | Architectural best practices, resiliency, and operational controls for Timeouts. | [timeouts.md](timeouts.md) |
| **Retries** | Architectural best practices, resiliency, and operational controls for Retries. | [retries.md](retries.md) |
| **Exponential Backoff** | Architectural best practices, resiliency, and operational controls for Exponential Backoff. | [exponential-backoff.md](exponential-backoff.md) |
| **Idempotency** | Architectural best practices, resiliency, and operational controls for Idempotency. | [idempotency.md](idempotency.md) |
| **Dead Letter Queues** | Asynchronous messaging, real-time protocols, and event-driven architecture for Dead Letter Queues. | [dead-letter-queues.md](dead-letter-queues.md) |
| **Backpressure** | Architectural best practices, resiliency, and operational controls for Backpressure. | [backpressure.md](backpressure.md) |
| **Health Checks** | Architectural best practices, resiliency, and operational controls for Health Checks. | [health-checks.md](health-checks.md) |
| **Chaos Engineering** | Architectural best practices, resiliency, and operational controls for Chaos Engineering. | [chaos-engineering.md](chaos-engineering.md) |
| **Network Partitions** | Architectural best practices, resiliency, and operational controls for Network Partitions. | [network-partitions.md](network-partitions.md) |
| **Clock Skew** | Architectural best practices, resiliency, and operational controls for Clock Skew. | [clock-skew.md](clock-skew.md) |

### Scaling & Compute Architecture

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Autoscaling** | Architectural best practices, resiliency, and operational controls for Autoscaling. | [autoscaling.md](autoscaling.md) |
| **Horizontal Scaling** | Architectural best practices, resiliency, and operational controls for Horizontal Scaling. | [horizontal-scaling.md](horizontal-scaling.md) |
| **Vertical Scaling** | Architectural best practices, resiliency, and operational controls for Vertical Scaling. | [vertical-scaling.md](vertical-scaling.md) |
| **Disaster Recovery** | Architectural best practices, resiliency, and operational controls for Disaster Recovery. | [disaster-recovery.md](disaster-recovery.md) |
| **Failover** | Architectural best practices, resiliency, and operational controls for Failover. | [failover.md](failover.md) |
| **Multi-Region Deployments** | Architectural best practices, resiliency, and operational controls for Multi-Region Deployments. | [multi-region-deployments.md](multi-region-deployments.md) |
| **Cost Optimization** | Architectural best practices, resiliency, and operational controls for Cost Optimization. | [cost-optimization.md](cost-optimization.md) |
| **Cold Starts** | Architectural best practices, resiliency, and operational controls for Cold Starts. | [cold-starts.md](cold-starts.md) |
| **Serverless Limits** | Architectural best practices, resiliency, and operational controls for Serverless Limits. | [serverless-limits.md](serverless-limits.md) |

### Security, Auth & Networking

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Secrets Management** | Security standards, access controls, and mitigation guidelines for Secrets Management. | [secrets-management.md](secrets-management.md) |
| **IAM** | Security standards, access controls, and mitigation guidelines for IAM. | [iam.md](iam.md) |
| **OAuth** | Security standards, access controls, and mitigation guidelines for OAuth. | [oauth.md](oauth.md) |
| **JWT Rotation** | Security standards, access controls, and mitigation guidelines for JWT Rotation. | [jwt-rotation.md](jwt-rotation.md) |
| **TLS** | Security standards, access controls, and mitigation guidelines for TLS. | [tls.md](tls.md) |
| **Encryption at Rest** | Security standards, access controls, and mitigation guidelines for Encryption at Rest. | [encryption-at-rest.md](encryption-at-rest.md) |
| **Encryption in Transit** | Security standards, access controls, and mitigation guidelines for Encryption in Transit. | [encryption-in-transit.md](encryption-in-transit.md) |
| **WAF** | Security standards, access controls, and mitigation guidelines for WAF. | [waf.md](waf.md) |
| **DDoS Protection** | Security standards, access controls, and mitigation guidelines for DDoS Protection. | [ddos-protection.md](ddos-protection.md) |
| **CORS** | Security standards, access controls, and mitigation guidelines for CORS. | [cors.md](cors.md) |
| **CSRF** | Security standards, access controls, and mitigation guidelines for CSRF. | [csrf.md](csrf.md) |
| **SQL Injection** | Security standards, access controls, and mitigation guidelines for SQL Injection. | [sql-injection.md](sql-injection.md) |
| **XSS** | Security standards, access controls, and mitigation guidelines for XSS. | [xss.md](xss.md) |
| **SSRF** | Security standards, access controls, and mitigation guidelines for SSRF. | [ssrf.md](ssrf.md) |

### Traffic Management & Edge

| Topic | Summary | Link |
| :--- | :--- | :--- |
| **Rate Limiting** | Control incoming and outgoing traffic rates to prevent resource exhaustion and abuse. | [rate-limiting.md](rate-limiting.md) |
| **Caching** | Store copies of frequently requested data in fast access storage layer. | [caching.md](caching.md) |
| **Load Balancing** | Distribute incoming network traffic across multiple servers or backends. | [load-balancing.md](load-balancing.md) |
| **Reverse Proxies** | Intermediate server forwarding client requests to target backend services. | [reverse-proxies.md](reverse-proxies.md) |
| **API Gateways** | Single entry point for API requests offering routing, security, and rate control. | [api-gateways.md](api-gateways.md) |
| **CDN** | Geographically distributed proxy network caching content close to end users. | [cdn.md](cdn.md) |
| **Edge Caching** | Executing cache logic and storing responses at edge locations near the client. | [edge-caching.md](edge-caching.md) |
| **Cache Invalidation** | Mechanisms (TTL, purge, tagging) for removing stale cached data. | [cache-invalidation.md](cache-invalidation.md) |
| **DNS** | Domain Name System resolving user-friendly domain names to IP addresses. | [dns.md](dns.md) |

---
*Total Documents: 111 topic prompt guides + 1 AGENTS.md index.*
