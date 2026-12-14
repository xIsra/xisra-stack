# Partial agentic system design checklist

Full item list for [SKILL.md](../SKILL.md). Agent-specific only. For classical distributed-systems items, use [system-design](../../system-design/references/checklist.md). Mark each item covered, missing, or N/A with evidence. Vendor names are examples only.

## 1. Requirements and agent boundaries

- Deterministic steps identified: auth, billing, CRUD, strict compliance checks, rigid workflows (detail and SLAs in system-design §1).
- Agentic steps identified: unstructured input parsing, multi-step planning, dynamic tool selection, synthesis, exception handling.
- Agent NFRs on top of baseline: TTFT, total task duration, hallucination tolerance, cost-per-task budgets.
- Human-in-the-loop triggers: exact confidence thresholds or high-risk actions (financial transactions, external emails, data deletion) that pause for human approval.
- Success metrics: task completion rate, hallucination tolerance, cost-per-task budgets.
- Simplest-pattern gate: eval a single LLM call, then a fixed workflow, before an autonomous agent (Anthropic, *Building effective agents*).
- system-design baseline attached or freshly run; its failures block ship.

## 2. Orchestration and control flow

- Orchestration pattern selected: Router/Triage (deterministic classifier or lightweight LLM routes to sub-agents or APIs); State Machine/DAG (for example LangGraph, Temporal) wrapping agentic loops in durable workflows; Supervisor-Worker (central planner delegates to constrained workers).
- Iteration caps: hard max_iterations / max_steps.
- Semantic loop detection: halt if same tool with identical args is called repeatedly.
- Explicit termination: explicit STOP / FINISH tool schemas.
- Execution timeouts: per-step LLM timeouts and global agent-workflow timeouts with graceful degradation (dependency timeouts/circuit breakers: system-design §8).
- Durable execution: checkpoint and resume for long runs so crashes do not lose progress.

## 3. Memory and context management

- Short-term: thread/session state persistence; context pruning/summarization (sliding window, token budgeting, tool output truncation). Backing store choice: system-design §5.
- Long-term: Semantic (RAG: vector DB + hybrid BM25 + dense, chunking, reranking); Episodic (past interactions, preferences, resolved trajectories); Procedural (dynamic few-shot or system prompt injection by task type).
- State synchronization: deterministic services and agents share a single source of truth without race conditions.
- Context engineering: just-in-time retrieval via references (paths, queries, IDs); compaction and tool-result clearing on long trajectories; sub-agent context isolation with distilled summaries returned upstream.

## 4. Tooling and action execution

- Tool schema design: strict JSON Schema / Pydantic with clear descriptions and constraints; keep tools per agent small (under 10-15).
- Idempotency keys on all state-mutating **tool** calls (HTTP Idempotency-Key headers: system-design §2).
- LLM-readable errors (for example "Invalid date format; expected YYYY-MM-DD"), not stack traces. Generic retry/backoff policy: system-design §8.
- Sandboxing agent-generated code/shell in isolated ephemeral environments (Firecracker, gVisor, Wasm).
- MCP (or equivalent) for tool integration: allowlist servers; treat tool descriptions and outputs as untrusted (tool-poisoning risk).
- Lethal trifecta check: do not combine private data access, untrusted content exposure, and an exfiltration channel in one agent without hard controls that break at least one leg.

## 5. Model serving and agent runtime

- Attach long-running agent work to queues/streams and stream tokens/tool progress over SSE/WebSockets designed in system-design §2 and §7.
- Model routing and gateway (LiteLLM, Portkey): small fast models for classification/extraction, frontier models for planning; multi-provider failover for 429s and outages.
- Prompt (prefix) caching for static instructions and large docs; semantic caching for repetitive queries (CDN/app cache topology: system-design §6).
- Agent identity: distinct identity per agent or workload; scoped, short-lived credentials; rotate or revoke on session end or HITL denial.

## 6. Guardrails, security and governance

- Prompt injection defense on user input and retrieved documents (indirect injection). Baseline AuthN/AuthZ, TLS, secrets, WAF: system-design §9.
- PII/PHI redaction before external LLM calls.
- Structured output validation via constrained decoding (Instructor, Outlines).
- Least privilege: agents inherit end-user permissions (OAuth scopes/RBAC), never global admin.
- Read/write separation of tools.
- Immutable audit logs of every prompt, tool call, args, response, human approval.
- Enforce authorization in the tool execution layer, not only via system-prompt instructions.

## 7. Agent cost and model rate limits

- Hard token/dollar caps per user, session, workflow (platform cost NFR and API rate limits: system-design §1-§2).
- Token-bucket rate limiting on TPM alongside RPM at the model gateway.
- Payload optimization: strip HTML/boilerplate from tool responses before they enter context.
- Optimize for cost per successful task, not price per token alone.

## 8. Observability and evaluation (LLMOps)

- Extend the system-design §10 OpenTelemetry baseline with GenAI semantic conventions for model, token, and tool spans (LangSmith, Arize Phoenix, and similar are optional backends).
- Offline evals in CI/CD: golden dataset of edge cases and adversarial inputs; component evals (tool selection, argument extraction, retrieval recall/precision); trajectory evals; end-to-end evals (LLM-as-judge with rubrics + deterministic assertions).
- Evals-first: define success metrics and golden cases before widening autonomy.
- Online monitoring: explicit feedback (thumbs, edits) and implicit signals (abandonment, escalations); alerts on fallback-rate spikes, loop terminations, latency regressions.
