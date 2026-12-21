# Classical system design checklist

Full item list for [SKILL.md](../SKILL.md). Mark each item covered, missing, or N/A with evidence. Vendor names are examples only. IDs are stable (S<section>.<item>).

## 1. Requirements and scope

- S1.1 Functional requirements: core user flows, system behaviors, API boundaries (from PRD).
- S1.2 NFRs: Availability (target SLA e.g. 99.9% vs 99.999%, RPO/RTO); Latency (p50, p95, p99); Consistency vs Availability (CAP/PACELC: CP vs AP).
- S1.3 Back-of-the-envelope: Traffic (DAU/MAU, read/write ratio, peak QPS); Storage (daily growth, 5-year retention, media vs metadata); Bandwidth and Memory (ingress/egress, working-set cache size, 80/20 rule).
- S1.4 Cost as an NFR: unit-cost and peak-spend budgets that constrain design choices early.
- S1.5 Stage declared (prototype, MVP, growth, scale); beyond-stage items N/A with revisit trigger.
- S1.6 Domain brief attached, or N/A (plain CRUD) with reason.

## 2. API design and communication protocols

- S2.1 API paradigm: REST, GraphQL, gRPC (internal), WebSockets/SSE (real-time/streaming).
- S2.2 Contract and versioning: strict schemas (OpenAPI/Protobuf), backward-compatible versioning (/v1/, headers).
- S2.3 Pagination and filtering: cursor-based over offset for large dynamic datasets.
- S2.4 Idempotency: client-generated Idempotency-Key headers for mutating ops (POST, PATCH, payments).
- S2.5 Rate limiting and throttling: token bucket, leaky bucket, sliding window per user/IP/API key (429).

## 3. Networking and traffic management

- S3.1 DNS and edge: GeoDNS, Anycast, DDoS mitigation (Cloudflare, AWS Shield).
- S3.2 CDN: static assets, media, cacheable edge API responses; cache-control headers and invalidation.
- S3.3 Load balancing: L4 vs L7; Round Robin, Least Connections, Consistent Hashing; active and passive health checks; TLS termination.
- S3.4 API gateway: centralized auth, TLS termination, routing, rate limiting, request/response transformation.

## 4. Compute and services architecture

- S4.1 Stateless application tier, horizontal scaling without session affinity.
- S4.2 Service decomposition: bounded contexts from domain brief become module candidates (monolith vs modular monolith vs microservices); avoid distributed monolith. Default to modular monolith until a real decomposition force appears.
- S4.3 Service discovery and mesh (Consul, CoreDNS; Istio, Linkerd) for mTLS, retries, traffic splitting.
- S4.4 Auto-scaling triggers (CPU, memory, custom QPS/queue-depth) and warm-up periods.
- S4.5 Platform engineering and IaC: infra and paved-path defaults defined as code (Terraform, Pulumi, Crossplane, or similar), not click-ops.
- S4.6 Reuse existing infra before adding any; list reused components.

## 5. Data storage and modeling

- S5.1 Database selection: Relational (PostgreSQL, MySQL: ACID, joins); Key-Value (Redis, DynamoDB: low latency, high write); Document (MongoDB: flexible schema); Wide-Column (Cassandra, ScyllaDB: massive writes, time-series/event logs); Search (Elasticsearch, OpenSearch); Object Storage (S3, GCS). Aggregates from the domain brief drive store and consistency choices.
- S5.2 Indexing: B-Tree, LSM-Tree, composite, covering indexes from read patterns; watch write amplification.
- S5.3 Replication: single-leader (read replicas, replication lag, read-your-own-writes); multi-leader or leaderless (quorum R + W > N, vector clocks/LWW).
- S5.4 Partitioning/Sharding: shard key to avoid hotspots/celebrity problem; consistent hashing or range partitioning; cross-shard query mitigation.

## 6. Caching strategy

- S6.1 Topology: client, CDN, reverse proxy, distributed in-memory (Redis/Memcached), local in-process.
- S6.2 Patterns: read (cache-aside vs read-through); write (write-through, write-behind, write-around).
- S6.3 Eviction and expiration: TTLs with jitter, LRU/LFU.
- S6.4 Failure modes: stampede/dogpile (locks or probabilistic early expiration); penetration (cache nulls or Bloom filters); avalanche (stagger TTLs, circuit-break fallback to DB).

## 7. Asynchronous processing and messaging

- S7.1 Task queues (RabbitMQ, SQS: point-to-point, worker pools, competing consumers) vs event streaming (Kafka, Pulsar: durable log, fan-out, event sourcing, replay). Domain events from the domain brief drive this section.
- S7.2 Delivery: at-least-once with idempotent consumers (do not rely on exactly-once claims). Domain events use the outbox and idempotent consumers.
- S7.3 Ordering: partition by entity ID (user_id, order_id) when strict ordering is needed.
- S7.4 DLQ for poison messages with alerting and replay tooling.

## 8. Reliability, fault tolerance and resiliency

- S8.1 Timeouts everywhere; retries with exponential backoff and jitter.
- S8.2 Circuit breakers.
- S8.3 Bulkheads: isolate thread/connection pools and compute per dependency.
- S8.4 Graceful degradation and load shedding: drop low-priority requests, serve stale data.
- S8.5 Distributed transactions: Saga (choreography or orchestration) and Transactional Outbox instead of 2PC.
- S8.6 Multi-region / DR: active-passive (warm/cold) vs active-active; failover drills.

## 9. Security and compliance

- S9.1 AuthN/AuthZ: OAuth 2.0 / OIDC, short-lived JWTs, RBAC/ABAC, mTLS internally.
- S9.2 Data protection: TLS 1.3 in transit, AES-256 at rest, envelope encryption via KMS, secrets rotation (Vault, AWS Secrets Manager).
- S9.3 Input validation and edge defense: schema sanitization, WAF (OWASP Top 10: SQLi, XSS, CSRF), CORS.
- S9.4 Compliance: data residency (GDPR), PII masking, retention, right-to-be-forgotten deletion pipelines.
- S9.5 Supply chain: SBOM generation, SLSA-aligned provenance, signed artifacts and image admission in CI/CD.

## 10. Observability, testing and deployment

- S10.1 Three pillars: metrics (Prometheus, Datadog; RED and USE methods); structured JSON logs with correlation IDs (X-Request-ID); distributed tracing. Default instrumentation to OpenTelemetry (Jaeger or other backends are interchangeable).
- S10.2 Alerting and SLOs: alert on symptoms (SLO burn rate, p99, error spikes), runbooks.
- S10.3 Deployment: blue/green, canary, rolling, feature flags, instant rollback.
- S10.4 Testing at scale: load, stress, soak, chaos engineering.
- S10.5 Cost and capacity signals live beside latency and errors in the same ops view.
