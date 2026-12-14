# Partial agentic system design checklist

Full item list for [SKILL.md](../SKILL.md). Mark each item covered, missing, or N/A with evidence. Vendor names are examples only.

## 1. Requirements and agent boundaries

- Functional and non-functional requirements: latency SLAs (TTFT, total task duration), throughput, availability, data consistency.
- Deterministic steps identified: auth, billing, CRUD, strict compliance checks, rigid workflows.
- Agentic steps identified: unstructured input parsing, multi-step planning, dynamic tool selection, synthesis, exception handling.
- Human-in-the-loop triggers: exact confidence thresholds or high-risk actions (financial transactions, external emails, data deletion) that pause for human approval.
- Success metrics: task completion rate, hallucination tolerance, cost-per-task budgets.
- Simplest-pattern gate: eval a single LLM call, then a fixed workflow, before an autonomous agent (Anthropic, *Building effective agents*).

## 2. Orchestration and control flow

- Orchestration pattern selected: Router/Triage (deterministic classifier or lightweight LLM routes to sub-agents or APIs); State Machine/DAG (for example LangGraph, Temporal) wrapping agentic loops in durable workflows; Supervisor-Worker (central planner delegates to constrained workers).
- Iteration caps: hard max_iterations / max_steps.
- Semantic loop detection: halt if same tool with identical args is called repeatedly.
- Explicit termination: explicit STOP / FINISH tool schemas.
- Execution timeouts: per-step LLM timeouts and global workflow timeouts with graceful degradation.
- Durable execution: checkpoint and resume for long runs so crashes do not lose progress.

## 3. Memory and context management

- Short-term: thread/session state persistence (Redis, Postgres); context pruning/summarization (sliding window, token budgeting, tool output truncation).
- Long-term: Semantic (RAG: vector DB + hybrid BM25 + dense, chunking, reranking); Episodic (past interactions, preferences, resolved trajectories); Procedural (dynamic few-shot or system prompt injection by task type).
- State synchronization: deterministic services and agents share a single source of truth without race conditions.
- Context engineering: just-in-time retrieval via references (paths, queries, IDs); compaction and tool-result clearing on long trajectories; sub-agent context isolation with distilled summaries returned upstream.

## 4. Tooling and action execution

- Tool schema design: strict JSON Schema / Pydantic with clear descriptions and constraints; keep tools per agent small (under 10-15).
- Idempotency keys on all state-mutating tool calls.
- Retries with exponential backoff for transient failures.
- LLM-readable errors (for example "Invalid date format; expected YYYY-MM-DD"), not stack traces.
- Sandboxing agent-generated code/shell in isolated ephemeral environments (Firecracker, gVisor, Wasm).
- MCP (or equivalent) for tool integration: allowlist servers; treat tool descriptions and outputs as untrusted (tool-poisoning risk).
- Lethal trifecta check: do not combine private data access, untrusted content exposure, and an exfiltration channel in one agent without hard controls that break at least one leg.

## 5. Data and infrastructure architecture

- Async communication via queues/event buses (Kafka, RabbitMQ, SQS) for long-running tasks.
- Streaming and UX via SSE or WebSockets for tokens, intermediate states, tool progress.
- Model routing and gateway (LiteLLM, Portkey): small fast models for classification/extraction, frontier models for planning; multi-provider failover for 429s and outages.
- Caching: prompt (prefix) caching for static instructions and large docs; semantic caching for repetitive queries.
- Agent identity: distinct identity per agent or workload; scoped, short-lived credentials; rotate or revoke on session end or HITL denial.

## 6. Guardrails, security and governance

- Prompt injection defense on user input and retrieved documents (indirect injection).
- PII/PHI redaction before external LLM calls.
- Structured output validation via constrained decoding (Instructor, Outlines).
- Least privilege: agents inherit end-user permissions (OAuth scopes/RBAC), never global admin.
- Read/write separation of tools.
- Immutable audit logs of every prompt, tool call, args, response, human approval.
- Enforce authorization in the tool execution layer, not only via system-prompt instructions.

## 7. Cost, FinOps and rate limiting

- Hard token/dollar caps per user, session, workflow.
- Token-bucket rate limiting on TPM alongside RPM.
- Payload optimization: strip HTML/boilerplate from tool responses.
- Optimize for cost per successful task, not price per token alone.

## 8. Observability and evaluation (LLMOps)

- Distributed tracing (OpenTelemetry, LangSmith, Arize Phoenix): full execution trees, latency, tokens, cost per span.
- Prefer OpenTelemetry GenAI semantic conventions for model, token, and tool spans so backends stay swappable.
- Offline evals in CI/CD: golden dataset of edge cases and adversarial inputs; component evals (tool selection, argument extraction, retrieval recall/precision); trajectory evals; end-to-end evals (LLM-as-judge with rubrics + deterministic assertions).
- Evals-first: define success metrics and golden cases before widening autonomy.
- Online monitoring: explicit feedback (thumbs, edits) and implicit signals (abandonment, escalations); alerts on fallback-rate spikes, loop terminations, latency regressions.
