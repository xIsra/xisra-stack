# Agentic system design checklist

Full item list for [SKILL.md](../SKILL.md). Agent-specific only. For classical distributed-systems items, use [system-design](../../system-design/references/checklist.md). Mark each item covered, missing, or N/A with evidence. Vendor names are examples only. IDs are stable (A<section>.<item>).

## 1. Requirements and agent boundaries

- A1.1 Deterministic steps identified: auth, billing, CRUD, strict compliance checks, rigid workflows (detail and SLAs in system-design §1).
- A1.2 Agentic steps identified: unstructured input parsing, multi-step planning, dynamic tool selection, synthesis, exception handling.
- A1.3 Agent NFRs on top of baseline: TTFT, total task duration, hallucination tolerance, cost-per-task budgets.
- A1.4 Autonomy level per agent or action class: suggest only, act with approval, act within limits.
- A1.5 Human-in-the-loop triggers: high-risk actions pause for approval; approver sees exact action and args; approval bound to hash/idempotency key; timeout defaults to deny; enforced in tool layer; decision logged.
- A1.6 Success metrics: task completion rate, hallucination tolerance, cost-per-task budgets.
- A1.7 Simplest-pattern gate: eval a single LLM call, then a fixed workflow, before an autonomous agent (Anthropic, *Building effective agents*).
- A1.8 system-design ledger and domain brief attached (or domain brief N/A for plain CRUD); system-design blockers block ship.

## 2. Orchestration and control flow

- A2.1 Orchestration pattern selected: Router/Triage; State Machine/DAG (for example LangGraph, Temporal) wrapping agentic loops; Supervisor-Worker.
- A2.2 Iteration caps: hard max_iterations / max_steps.
- A2.3 Repeat and no-progress detection: halt on identical or near-identical calls, or no state change across N steps.
- A2.4 Explicit termination: explicit STOP / FINISH tool schemas.
- A2.5 Execution timeouts: per-step LLM timeouts and global agent-workflow timeouts with graceful degradation (dependency timeouts/circuit breakers: system-design §8).
- A2.6 Durable execution: checkpoint and resume for long runs so crashes do not lose progress.
- A2.7 Multi-agent only when a single agent with good tools fails evals or context limits.
- A2.8 Global kill switch and per-tool disable flags; undo/compensation for side effects; dry-run or plan-then-execute for destructive tools.
- A2.9 Failure taxonomy: tool error, bad args, loop, injection, stale context, partial completion, provider outage.
- A2.10 Budget exhausted: hand off to a human with state preserved.

## 3. Memory and context management

- A3.1 Short-term: thread/session state persistence; context pruning/summarization (sliding window, token budgeting, tool output truncation). Backing store choice: system-design §5.
- A3.2 Long-term: Semantic (RAG: vector DB + hybrid BM25 + dense, chunking, reranking); Episodic (past interactions, preferences, resolved trajectories); Procedural (dynamic few-shot or system prompt injection by task type).
- A3.3 State synchronization: deterministic services and agents share a single source of truth without race conditions.
- A3.4 Context engineering: just-in-time retrieval via references (paths, queries, IDs); compaction and tool-result clearing on long trajectories; sub-agent context isolation with distilled summaries returned upstream.
- A3.5 Memory writes treated as a poisoning vector: validate writes, isolate per user, and set retention limits and a deletion path.

## 4. Tooling and action execution

- A4.1 Tools exposed as domain commands from the DDD brief, named in the ubiquitous language (for example `invoice.markAsPaid`); never raw SQL, generic CRUD, or field setters; invariants enforced in the aggregate outside the model.
- A4.2 Tool schema design: strict JSON Schema / Pydantic with clear descriptions and constraints; keep tools per agent small (under 10-15).
- A4.3 Idempotency keys on all state-mutating **tool** calls (HTTP Idempotency-Key headers: system-design §2).
- A4.4 LLM-readable errors (for example "Invalid date format; expected YYYY-MM-DD"), not stack traces. Generic retry/backoff policy: system-design §8.
- A4.5 Sandboxing agent-generated code/shell in isolated ephemeral environments (Firecracker, gVisor, Wasm).
- A4.6 MCP (or equivalent): pin tool and server versions; review description diffs as prompt changes; per-tool metadata (read-only, destructive, idempotent hints, owner); server annotations untrusted; server-side validation; scoped OAuth for remote servers; contract tests (schema, error shape, idempotency replay); allowlist servers.
- A4.7 Lethal trifecta check: do not combine private data access, untrusted content exposure, and an exfiltration channel in one agent without hard controls that break at least one leg.
- A4.8 Global kill switch, per-tool disable, undo/compensation, dry-run or plan-then-execute for destructive tools.

## 5. Model serving and agent runtime

- A5.1 Attach long-running agent work to queues/streams and stream tokens/tool progress over SSE/WebSockets designed in system-design §2 and §7.
- A5.2 Model routing and gateway (LiteLLM, Portkey): small fast models for classification/extraction, frontier models for planning; multi-provider failover for 429s and outages.
- A5.3 Model pinning: exact snapshot IDs (not aliases); record model, prompt, and tool-schema versions on every trace and eval run; changes through offline evals with rollback; track provider deprecations.
- A5.4 Prompt (prefix) caching for static instructions and large docs; semantic caching for repetitive queries (CDN/app cache topology: system-design §6).
- A5.5 Identity: acting for a user uses intersection of agent scope and user scope (on-behalf-of token); autonomous runs use a dedicated least-privilege identity; rotate or revoke on session end or HITL denial.

## 6. Guardrails, security and governance

- A6.1 Prompt injection defense: tool, retrieved, and sub-agent output is data, never instructions; mark untrusted spans. Baseline AuthN/AuthZ, TLS, secrets, WAF: system-design §9.
- A6.2 Rule of Two: a session gets at most two of untrusted input, sensitive data, external state change or exfiltration; otherwise require approval or split agents (OWASP Top 10 for Agentic Applications 2026).
- A6.3 Egress allowlist; do not render model-supplied URLs or images to untrusted viewers; injection test set in evals.
- A6.4 Redact sensitive data per PRD classification before external LLM calls.
- A6.5 Structured output validation via provider structured outputs or constrained decoding (Outlines), or validate-and-retry (Instructor).
- A6.6 Approval gates: exact action and args shown; bound to hash/idempotency key; timeout denies; enforced in tool layer; decision logged.
- A6.7 Identity mirror: on-behalf-of intersection for user-acting runs; dedicated least-privilege for autonomous runs; read/write tool separation; never global admin.
- A6.8 Immutable audit logs of every prompt, tool call, args, response, human approval, with retention limits, PII redaction, and a deletion path.
- A6.9 Enforce authorization in the tool execution layer, not only via system-prompt instructions.

## 7. Agent cost and model rate limits

- A7.1 Hard token/dollar caps per user, session, workflow (platform cost NFR and API rate limits: system-design §1-§2).
- A7.2 Token-bucket rate limiting on TPM alongside RPM at the model gateway.
- A7.3 Payload optimization: strip HTML/boilerplate from tool responses before they enter context.
- A7.4 Optimize for cost per successful task, not price per token alone.
- A7.5 Budget exhausted: hand off to a human with state preserved.

## 8. Observability and evaluation (LLMOps)

- A8.1 Extend the system-design §10 OpenTelemetry baseline with GenAI semantic conventions for model, token, and tool spans; record pinned model snapshot ID, prompt version, and tool-schema version on every span (LangSmith, Arize Phoenix, and similar are optional backends).
- A8.2 Offline evals in CI/CD: golden sets from real traces, failures, and adversarial cases, versioned; component evals (tool selection, argument extraction, retrieval recall/precision); trajectory evals; end-to-end evals.
- A8.3 Run N times per case and report pass rate; calibrate LLM judges against human labels; prefer deterministic assertions.
- A8.4 CI gate with numeric thresholds and zero regression on safety cases; every incident becomes an eval case; include injection cases.
- A8.5 Evals-first: define success metrics and golden cases before widening autonomy.
- A8.6 Online monitoring: explicit feedback (thumbs, edits) and implicit signals (abandonment, escalations); alerts on fallback-rate spikes, loop terminations, latency regressions.
