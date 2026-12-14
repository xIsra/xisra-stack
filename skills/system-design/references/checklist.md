# Classical system design checklist

Full item list for [SKILL.md](../SKILL.md). Mark each item covered, missing, or N/A with evidence. Vendor names are examples only.

## 1. Requirements and scope

- Functional requirements: core user flows, system behaviors, API boundaries.
- NFRs: Availability (target SLA e.g. 99.9% vs 99.999%, RPO/RTO); Latency (p50, p95, p99); Consistency vs Availability (CAP/PACELC: CP vs AP).
- Back-of-the-envelope: Traffic (DAU/MAU, read/write ratio, peak QPS); Storage (daily growth, 5-year retention, media vs metadata); Bandwidth and Memory (ingress/egress, working-set cache size, 80/20 rule).
- Cost as an NFR: unit-cost and peak-spend budgets that constrain design choices early.

## 2. API design and communication protocols

- API paradigm: REST, GraphQL, gRPC (internal), WebSockets/SSE (real-time/streaming).
- Contract and versioning: strict schemas (OpenAPI/Protobuf), backward-compatible versioning (/v1/, headers).
- Pagination and filtering: cursor-based over offset for large dynamic datasets.
- Idempotency: client-generated Idempotency-Key headers for mutating ops (POST, PATCH, payments).
- Rate limiting and throttling: token bucket, leaky bucket, sliding window per user/IP/API key (429).

## 3. Networking and traffic management

- DNS and edge: GeoDNS, Anycast, DDoS mitigation (Cloudflare, AWS Shield).
- CDN: static assets, media, cacheable edge API responses; cache-control headers and invalidation.
- Load balancing: L4 vs L7; Round Robin, Least Connections, Consistent Hashing; active and passive health checks; TLS termination.
- API gateway: centralized auth, TLS termination, routing, rate limiting, request/response transformation.

## 4. Compute and services architecture

- Stateless application tier, horizontal scaling without session affinity.
- Service decomposition: bounded contexts (monolith vs modular monolith vs microservices), avoid distributed monolith. Default to modular monolith until a real decomposition force appears.
- Service discovery and mesh (Consul, CoreDNS; Istio, Linkerd) for mTLS, retries, traffic splitting.
- Auto-scaling triggers (CPU, memory, custom QPS/queue-depth) and warm-up periods.
- Platform engineering and IaC: infra and paved-path defaults defined as code (Terraform, Pulumi, Crossplane, or similar), not click-ops.

## 5. Data storage and modeling

- Database selection: Relational (PostgreSQL, MySQL: ACID, joins); Key-Value (Redis, DynamoDB: low latency, high write); Document (MongoDB: flexible schema); Wide-Column (Cassandra, ScyllaDB: massive writes, time-series/event logs); Search (Elasticsearch, OpenSearch); Object Storage (S3, GCS).
- Indexing: B-Tree, LSM-Tree, composite, covering indexes from read patterns; watch write amplification.
- Replication: single-leader (read replicas, replication lag, read-your-own-writes); multi-leader or leaderless (quorum R + W > N, vector clocks/LWW).
- Partitioning/Sharding: shard key to avoid hotspots/celebrity problem; consistent hashing or range partitioning; cross-shard query mitigation.

## 6. Caching strategy

- Topology: client, CDN, reverse proxy, distributed in-memory (Redis/Memcached), local in-process.
- Patterns: read (cache-aside vs read-through); write (write-through, write-behind, write-around).
- Eviction and expiration: TTLs with jitter, LRU/LFU.
- Failure modes: stampede/dogpile (locks or probabilistic early expiration); penetration (cache nulls or Bloom filters); avalanche (stagger TTLs, circuit-break fallback to DB).

## 7. Asynchronous processing and messaging

- Task queues (RabbitMQ, SQS: point-to-point, worker pools, competing consumers) vs event streaming (Kafka, Pulsar: durable log, fan-out, event sourcing, replay).
- Delivery: at-least-once with idempotent consumers (do not rely on exactly-once claims).
- Ordering: partition by entity ID (user_id, order_id) when strict ordering is needed.
- DLQ for poison messages with alerting and replay tooling.

## 8. Reliability, fault tolerance and resiliency

- Timeouts everywhere; retries with exponential backoff and jitter.
- Circuit breakers.
- Bulkheads: isolate thread/connection pools and compute per dependency.
- Graceful degradation and load shedding: drop low-priority requests, serve stale data.
- Distributed transactions: Saga (choreography or orchestration) and Transactional Outbox instead of 2PC.
- Multi-region / DR: active-passive (warm/cold) vs active-active; failover drills.

## 9. Security and compliance

- AuthN/AuthZ: OAuth 2.0 / OIDC, short-lived JWTs, RBAC/ABAC, mTLS internally.
- Data protection: TLS 1.3 in transit, AES-256 at rest, envelope encryption via KMS, secrets rotation (Vault, AWS Secrets Manager).
- Input validation and edge defense: schema sanitization, WAF (OWASP Top 10: SQLi, XSS, CSRF), CORS.
- Compliance: data residency (GDPR), PII masking, retention, right-to-be-forgotten deletion pipelines.
- Supply chain: SBOM generation, SLSA-aligned provenance, signed artifacts and image admission in CI/CD.

## 10. Observability, testing and deployment

- Three pillars: metrics (Prometheus, Datadog; RED and USE methods); structured JSON logs with correlation IDs (X-Request-ID); distributed tracing. Default instrumentation to OpenTelemetry (Jaeger or other backends are interchangeable).
- Alerting and SLOs: alert on symptoms (SLO burn rate, p99, error spikes), runbooks.
- Deployment: blue/green, canary, rolling, feature flags, instant rollback.
- Testing at scale: load, stress, soak, chaos engineering.
- Cost and capacity signals live beside latency and errors in the same ops view.
