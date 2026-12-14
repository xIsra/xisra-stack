---
name: agentic-system-design
description: Use when designing or reviewing a system that mixes deterministic services with AI agents.
---

# Agentic system design

Design or review a hybrid architecture: deterministic software (APIs, databases, state machines) plus bounded autonomous AI agents (reasoning loops, tool execution, dynamic routing). Walk the sections in order. Each section ends in a CHECKPOINT you must pass before moving on.

For the full item-by-item checklist, see [references/checklist.md](references/checklist.md).

## Workflow

1. **Scope.** Name the system boundary, primary users, and whether this is a greenfield design or a review of an existing one. Prefer the simplest pattern that works: a single LLM call, then a fixed workflow, then an autonomous agent only when steps cannot be predefined (see Anthropic, *Building effective agents*).
2. **Walk sections 1-8 in order.** For each section, apply the checklist items, fold in current practices noted inline, and record evidence (doc links, configs, metrics, or "missing").
3. **Mark each CHECKPOINT** as Pass, Fail, or N/A. Fail means a gap with a concrete fix. N/A needs a one-line reason.
4. **Output.** Produce a design doc (greenfield) or a review (existing) that includes:
   - Pattern chosen (single call / workflow / agent) and why simpler options were rejected
   - Checkpoint ledger (section, status, evidence)
   - Gaps ranked by risk (security and data loss first, then correctness, then cost/latency)
   - Next actions with owners when known

Do not invent product, vendor, or compliance facts. Treat vendor names below as examples only.

## 1. Requirements and agent boundaries

Separate what must be deterministic from what may be agentic. Capture latency SLAs (TTFT, total task duration), throughput, availability, consistency, HITL triggers (confidence thresholds or high-risk actions), and success metrics (completion rate, hallucination tolerance, cost-per-task).

Start simple: prove a single LLM call or fixed workflow with evals before granting an agent a reasoning loop. Escalate autonomy only when open-ended tool choice is required.

**CHECKPOINT**

- Which steps are deterministic, which are agentic, and why?
- What are the latency, cost, and completion targets, with numbers?
- Which actions require human approval before side effects?
- Why is a simpler pattern (single call or workflow) insufficient, if an agent is proposed?

## 2. Orchestration and control flow

Pick a control pattern: router/triage, state machine/DAG wrapping agentic loops, or supervisor-worker. Cap iterations, detect semantic loops (same tool + identical args), expose explicit STOP/FINISH tools, and set per-step plus global timeouts with graceful degradation.

For long runs, use durable execution with checkpoint/resume so a crash does not lose progress (workflow engines such as Temporal are one option). Prefer predefined workflows when the path is known; reserve free-form agents for genuinely open-ended tasks.

**CHECKPOINT**

- Which orchestration pattern is selected, and what wraps the agentic loop?
- What are max_iterations, per-step timeout, and global timeout?
- How do loops halt (semantic repeat detection and explicit termination)?
- Can a mid-run failure resume from a durable checkpoint?

## 3. Memory and context management

Cover short-term session state, pruning/summarization, and long-term semantic (RAG), episodic, and procedural memory. Keep one source of truth shared with deterministic services, without race conditions.

Apply context engineering: just-in-time retrieval via lightweight references instead of stuffing everything up front; compact or clear stale tool results; isolate sub-agent contexts and return distilled summaries to the parent.

**CHECKPOINT**

- Where does session state live, and how is the context window budgeted?
- What is retrieved just-in-time vs preloaded, and how is compaction triggered?
- How do agents and deterministic services share state without races?
- Do sub-agents get isolated context and return summaries only?

## 4. Tooling and action execution

Design strict tool schemas (JSON Schema / Pydantic), keep tools per agent small (under 10-15), require idempotency keys on mutating calls, retry with backoff, return LLM-readable errors, and sandbox generated code/shell.

Prefer MCP (or equivalent) for tool integration, but treat tool descriptions and outputs as untrusted. Watch for tool poisoning and the lethal trifecta: private data + untrusted content + an exfiltration channel. Avoid giving one agent all three without hard controls.

**CHECKPOINT**

- Are schemas strict, tool counts bounded, and mutating calls idempotent?
- Are errors LLM-readable, and is untrusted code sandboxed?
- How are MCP/tool servers allowlisted and their outputs treated as untrusted?
- Does any agent hold the lethal trifecta, and if so, what breaks that triangle?

## 5. Data and infrastructure architecture

Use queues/event buses for long work, SSE/WebSockets for streaming UX, a model gateway for routing and failover, and prompt/semantic caching where safe.

Give each agent a distinct identity with scoped, short-lived credentials (OAuth/OIDC or workload identity), never a shared long-lived admin key. Rotate and revoke on session end or HITL denial.

**CHECKPOINT**

- How do long-running tasks move across async boundaries, and how does the UI stream progress?
- How are models routed (small vs frontier) and how does failover work on 429/outage?
- What is cached (prefix vs semantic), and what must never be cached?
- Does each agent identity have scoped, short-lived credentials?

## 6. Guardrails, security and governance

Defend against direct and indirect prompt injection, redact PII/PHI before external LLM calls, validate structured outputs (constrained decoding), enforce least privilege and end-user permission inheritance, separate read/write tools, and keep immutable audit logs.

Enforce permission checks in the tool execution layer, not only in the system prompt. Log prompts, tool calls, args, responses, and human approvals.

**CHECKPOINT**

- How is prompt injection handled for user input and retrieved/tool content?
- Where is PII/PHI redacted, and how is structured output validated?
- Do agents inherit end-user scopes, with read/write tool separation?
- Is every prompt, tool call, and approval written to an immutable audit log?

## 7. Cost, FinOps and rate limiting

Set hard token/dollar caps per user, session, and workflow. Rate-limit TPM and RPM. Strip boilerplate from tool payloads. Track cost per successful task, not only per token.

**CHECKPOINT**

- What are the hard caps per user, session, and workflow?
- Are both TPM and RPM limited, and what happens when a cap is hit?
- How are tool payloads trimmed before they enter the context?
- What is the cost-per-successful-task budget, and who gets the alert?

## 8. Observability and evaluation (LLMOps)

Trace full execution trees with latency, tokens, and cost per span. Prefer OpenTelemetry GenAI semantic conventions for portability; vendor UIs (LangSmith, Arize Phoenix, and similar) are optional backends. Build evals before widening autonomy: golden sets, component evals (tool selection, args, retrieval), trajectory evals, and end-to-end checks (rubrics plus deterministic assertions). Monitor online feedback and alert on fallback spikes, loop kills, and latency regressions.

**CHECKPOINT**

- Are traces emitted with GenAI-compatible attributes (model, tokens, tool spans)?
- Do offline evals run in CI, including trajectory and adversarial cases?
- What online signals and alerts detect drift or runaway loops?
- Were evals defined before expanding from workflow to autonomous agent?

## Deliverable shape

```text
System: <name and boundary>
Pattern: single-call | workflow | agent (+ why simpler failed)
Checkpoints:
  1 Requirements ... Pass|Fail|N/A - <evidence>
  2 Orchestration ...
  ...
Gaps (risk order):
  1. <gap> - <impact> - <fix>
Next actions: <one or two concrete steps>
```
