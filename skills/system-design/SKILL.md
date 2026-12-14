---
name: system-design
description: Use when designing or reviewing the architecture of a software system or service.
metadata:
  related_skills: agentic-system-design, prd-review, domain-driven-design
---

# System design

Design or review a classical distributed system: requirements, APIs, networking, compute, storage, caching, messaging, reliability, security, and operations. Walk the sections in order. Each section ends in a CHECKPOINT you must pass before moving on.

For the full item-by-item checklist, see [references/checklist.md](references/checklist.md).

If the system includes LLM agents or tool-using autonomy, finish this skill for the deterministic plane, then continue with [agentic-system-design](../agentic-system-design/SKILL.md).

## Workflow

1. **Scope.** Name the system boundary, users, and whether this is greenfield or a review. An approved PRD from [prd-review](../prd-review/SKILL.md) is the recommended input for requirements; it is not a hard gate. Default to a modular monolith with clear module boundaries; split into services only when deploy cadence, team ownership, failure isolation, or scaling/compliance forces it.
2. **Walk sections 1-10 in order.** Apply checklist items, fold in practices noted inline, and record evidence (docs, configs, metrics, or "missing").
3. **Mark each CHECKPOINT** as Pass, Fail, or N/A. Fail needs a concrete fix. N/A needs a one-line reason.
4. **Output.** A design doc or review with: architecture sketch (components and data flow), checkpoint ledger, gaps ranked by risk (data loss and security first, then correctness, then cost/latency), and next actions.

Do not invent product, vendor, or compliance facts. Treat vendor names as examples only.

## 1. Requirements and scope

Capture functional flows and API boundaries. Set NFRs: availability (SLA, RPO/RTO), latency (p50/p95/p99), consistency vs availability (CAP/PACELC). Run back-of-the-envelope estimates for traffic, storage growth, bandwidth, and working-set cache size. Treat **cost** as an NFR with a budget (unit cost, peak spend), not a late optimization.

**CHECKPOINT**

- What are the core user flows and API boundaries?
- What are the availability, latency, and consistency targets, with numbers?
- Do the traffic/storage/bandwidth envelopes match the proposed scale?
- What is the cost budget, and which design choices are driven by it?

## 2. API design and communication protocols

Choose REST, GraphQL, gRPC (internal), or WebSockets/SSE for streaming. Enforce strict schemas (OpenAPI/Protobuf), backward-compatible versioning, cursor pagination, Idempotency-Key on mutating ops, and per-user/IP/key rate limits that return 429.

**CHECKPOINT**

- Which API paradigm fits each client, and why?
- How are contracts versioned without breaking callers?
- Are mutating operations idempotent, and how is pagination done for large sets?
- Where is rate limiting enforced, and what is the client-visible behavior?

## 3. Networking and traffic management

Plan DNS/edge (GeoDNS, Anycast, DDoS mitigation), CDN for static and cacheable responses, L4/L7 load balancing with health checks and TLS termination, and an API gateway for auth, routing, and throttling.

**CHECKPOINT**

- How does traffic enter the system at the edge, and what is cached there?
- What load-balancing algorithm and health checks are used?
- Where does TLS terminate, and what does the gateway own vs each service?
- How is DDoS and abuse traffic shed before it hits origin?

## 4. Compute and services architecture

Keep the app tier stateless and horizontally scalable. Prefer a modular monolith until a decomposition force is real; avoid a distributed monolith. Use service discovery and a mesh only when you need mTLS, retries, or traffic splitting across many services. Auto-scale on CPU/memory/custom QPS or queue depth with warm-up. Manage infra as code (Terraform, Pulumi, Crossplane, or similar) on a paved platform path rather than one-off consoles.

**CHECKPOINT**

- Is the compute tier stateless, and what forces (if any) justify multiple deployables?
- How are module or service boundaries drawn to avoid a distributed monolith?
- What triggers scale-out, and is warm-up accounted for?
- Is infrastructure defined and reviewable as code?

## 5. Data storage and modeling

Pick stores by access pattern: relational, key-value, document, wide-column, search, object. Design indexes from reads, plan replication (single-leader vs multi-leader/leaderless), and shard with a key that avoids hotspots. Mitigate cross-shard queries up front.

**CHECKPOINT**

- Which store fits each workload, and what consistency does it provide?
- How do indexes and write amplification match the read/write ratio?
- What is the replication model, and how are stale reads handled?
- What is the shard key, and how are hotspots and cross-shard queries avoided?

## 6. Caching strategy

Place caches at client, CDN, reverse proxy, distributed memory, and/or in-process layers. Choose read (cache-aside vs read-through) and write (write-through, write-behind, write-around) patterns. Set TTLs with jitter and LRU/LFU eviction. Defend against stampede, penetration, and avalanche.

**CHECKPOINT**

- Which cache layers exist, and what lives in each?
- Which read/write pattern is used per data class?
- How are TTL, jitter, and eviction configured?
- How are stampede, penetration, and avalanche mitigated?

## 7. Asynchronous processing and messaging

Use task queues for point-to-point work and event streams for durable fan-out, sourcing, and replay. Assume at-least-once delivery with idempotent consumers. Partition by entity ID when order matters. Route poison messages to a DLQ with alerts and replay tooling.

**CHECKPOINT**

- Queue vs stream: which fits each async path, and why?
- How do consumers stay idempotent under at-least-once delivery?
- When is ordering required, and how is the partition key chosen?
- Is there a DLQ with alerting and a documented replay path?

## 8. Reliability, fault tolerance and resiliency

Timeouts everywhere; retries with exponential backoff and jitter; circuit breakers; bulkheads per dependency; graceful degradation and load shedding. Prefer Saga and Transactional Outbox over 2PC. Plan multi-region DR (active-passive vs active-active) and run failover drills.

**CHECKPOINT**

- Are timeouts, retries, circuit breakers, and bulkheads defined per dependency?
- What degrades first under overload, and what is shed?
- How are multi-step writes coordinated without 2PC?
- What is the DR topology, RPO/RTO, and last drill date?

## 9. Security and compliance

AuthN/AuthZ via OAuth 2.0/OIDC, short-lived JWTs, RBAC/ABAC, mTLS internally. Protect data with TLS 1.3, encryption at rest, KMS envelope encryption, and rotated secrets. Validate input at the edge (WAF, OWASP Top 10, CORS). Meet residency, PII masking, retention, and deletion needs. Add supply-chain controls: SBOM generation, SLSA-aligned provenance, and signed artifacts in CI.

**CHECKPOINT**

- How are callers authenticated and authorized end to end?
- How are secrets, transit, and at-rest data protected and rotated?
- What edge defenses and input validation exist?
- Are SBOM/provenance/signing in the build, and are residency/deletion paths real?

## 10. Observability, testing and deployment

Default to OpenTelemetry for traces, metrics, and correlated logs (RED/USE). Alert on SLO burn rate and user-visible symptoms, with runbooks. Deploy via blue/green, canary, or rolling with feature flags and instant rollback. Test with load, stress, soak, and chaos. Keep cost and capacity signals next to latency and errors.

**CHECKPOINT**

- Are metrics, logs, and traces correlated with a request ID via OpenTelemetry?
- Do alerts fire on SLO burn / symptoms, with runbooks attached?
- How do you ship, roll back, and flag-kill a bad release?
- Which load/chaos tests prove the NFRs before peak?

## Deliverable shape

```text
System: <name and boundary>
Style: modular-monolith | services | other (+ forces)
Checkpoints:
  1 Requirements ... Pass|Fail|N/A - <evidence>
  2 API ...
  ...
Gaps (risk order):
  1. <gap> - <impact> - <fix>
Next actions: <one or two concrete steps>
Agentic follow-up: none | continue with agentic-system-design
```
