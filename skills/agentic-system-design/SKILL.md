---
name: agentic-system-design
description: Use when designing or reviewing a system that mixes deterministic services with AI agents.
metadata:
  requires: system-design
  related_skills: prd-review, domain-driven-design
---

# Agentic system design

Design or review a hybrid architecture: deterministic software (APIs, databases, state machines) plus bounded autonomous AI agents (reasoning loops, tool execution, dynamic routing). This skill covers **agent-specific** concerns only. Walk the sections in order. Each section ends in a CHECKPOINT you must pass before moving on.

**Requires [system-design](../system-design/SKILL.md).** Classic distributed-systems topics (API rate limits, generic retries, caching topology, queues/streams, base tracing, DR, IaC) live there. Do not re-litigate them here; cite that review's section and status.

For the full item-by-item checklist, see [references/checklist.md](references/checklist.md).

## Workflow

1. **Deterministic baseline.** An approved PRD from [prd-review](../prd-review/SKILL.md) is the recommended input for requirements; it is not a hard gate. Run [system-design](../system-design/SKILL.md) (or attach an existing review) for the non-agent plane. Record its checkpoint ledger. Failures there block shipping even if agent sections look green.
2. **Scope the agentic slice.** Name which steps are agentic vs deterministic. Prefer the simplest pattern that works: a single LLM call, then a fixed workflow, then an autonomous agent only when steps cannot be predefined (see Anthropic, *Building effective agents*).
3. **Walk sections 1-8 in order.** Apply agent-specific checklist items only. Where a concern is already covered by system-design, write `see system-design §N` and move on.
4. **Mark each CHECKPOINT** as Pass, Fail, or N/A. Fail means a gap with a concrete fix. N/A needs a one-line reason.
5. **Output.** A design doc or review that includes:
   - Link or summary of the system-design baseline
   - Pattern chosen (single call / workflow / agent) and why simpler options were rejected
   - Checkpoint ledger (section, status, evidence)
   - Gaps ranked by risk (security and data loss first, then correctness, then cost/latency)
   - Next actions with owners when known

Do not invent product, vendor, or compliance facts. Treat vendor names below as examples only.

## 1. Requirements and agent boundaries

Separate deterministic steps (owned by system-design) from agentic ones. Add agent NFRs on top of the baseline: TTFT, total task duration, hallucination tolerance, cost-per-task, and HITL triggers (confidence thresholds or high-risk actions such as payments, external email, deletion).

Start simple: prove a single LLM call or fixed workflow with evals before granting an agent a reasoning loop.

**CHECKPOINT**

- Which steps are deterministic vs agentic, and is the system-design baseline attached?
- What are the agent latency, cost-per-task, and completion targets, with numbers?
- Which actions require human approval before side effects?
- Why is a simpler pattern (single call or workflow) insufficient, if an agent is proposed?

## 2. Orchestration and control flow

Pick a control pattern: router/triage, state machine/DAG wrapping agentic loops, or supervisor-worker. Cap iterations, detect semantic loops (same tool + identical args), expose explicit STOP/FINISH tools, and set per-step LLM plus global agent-workflow timeouts with graceful degradation.

For long runs, use durable execution with checkpoint/resume so a crash does not lose progress (workflow engines such as Temporal are one option). Prefer predefined workflows when the path is known; reserve free-form agents for open-ended tasks. General dependency timeouts, circuit breakers, and bulkheads stay in system-design §8.

**CHECKPOINT**

- Which orchestration pattern is selected, and what wraps the agentic loop?
- What are max_iterations, per-step LLM timeout, and global agent-workflow timeout?
- How do loops halt (semantic repeat detection and explicit termination)?
- Can a mid-run failure resume from a durable checkpoint?

## 3. Memory and context management

Cover agent short-term session/thread state, pruning/summarization, and long-term semantic (RAG), episodic, and procedural memory. Keep one source of truth with deterministic services (no races). Store and cache topology for those backends is system-design §5-§6.

Apply context engineering: just-in-time retrieval via lightweight references; compact or clear stale tool results; isolate sub-agent contexts and return distilled summaries to the parent.

**CHECKPOINT**

- Where does agent session state live, and how is the context window budgeted?
- What is retrieved just-in-time vs preloaded, and how is compaction triggered?
- How do agents and deterministic services share state without races?
- Do sub-agents get isolated context and return summaries only?

## 4. Tooling and action execution

Design strict tool schemas (JSON Schema / Pydantic), keep tools per agent small (under 10-15), require idempotency keys on mutating **tool** calls, return LLM-readable errors (not stack traces), and sandbox generated code/shell. Generic HTTP retries and API Idempotency-Key headers are system-design §2 and §8; here only tool-call semantics matter.

Prefer MCP (or equivalent) for tool integration, but treat tool descriptions and outputs as untrusted. Watch for tool poisoning and the lethal trifecta: private data + untrusted content + an exfiltration channel. Avoid giving one agent all three without hard controls.

**CHECKPOINT**

- Are schemas strict, tool counts bounded, and mutating tool calls idempotent?
- Are errors LLM-readable, and is untrusted code sandboxed?
- How are MCP/tool servers allowlisted and their outputs treated as untrusted?
- Does any agent hold the lethal trifecta, and if so, what breaks that triangle?

## 5. Model serving and agent runtime

Wire agents into the async and streaming plane designed in system-design §2 and §7 (queues/streams for long work; SSE/WebSockets for tokens and tool progress). Add a model gateway for routing and failover: small fast models for classification/extraction, frontier models for planning; multi-provider failover on 429s and outages.

Use **prompt (prefix) caching** for static instructions and large docs, and **semantic caching** for repetitive queries. Generic CDN/app cache layers stay in system-design §6.

Give each agent a distinct identity with scoped, short-lived credentials (OAuth/OIDC or workload identity), never a shared long-lived admin key. Rotate and revoke on session end or HITL denial.

**CHECKPOINT**

- How do agent runs attach to the baseline async and streaming paths?
- How are models routed (small vs frontier) and how does failover work on 429/outage?
- What is prompt- vs semantic-cached, and what must never be cached?
- Does each agent identity have scoped, short-lived credentials?

## 6. Guardrails, security and governance

Baseline AuthN/AuthZ, TLS, secrets, WAF, and compliance are system-design §9. Here: defend against direct and indirect prompt injection, redact PII/PHI before external LLM calls, validate structured outputs (constrained decoding), enforce least privilege so agents inherit end-user permissions (never global admin), separate read/write tools, and keep immutable audit logs of prompts, tool calls, args, responses, and human approvals.

Enforce permission checks in the tool execution layer, not only in the system prompt.

**CHECKPOINT**

- How is prompt injection handled for user input and retrieved/tool content?
- Where is PII/PHI redacted, and how is structured output validated?
- Do agents inherit end-user scopes, with read/write tool separation?
- Is every prompt, tool call, and approval written to an immutable audit log?

## 7. Agent cost and model rate limits

API-gateway rate limits and platform FinOps are system-design §1-§2. Here set hard **token/dollar** caps per user, session, and workflow; rate-limit **TPM and RPM** at the model gateway; strip HTML/boilerplate from tool payloads before they enter context; track cost per successful task, not only per token.

**CHECKPOINT**

- What are the hard token/dollar caps per user, session, and workflow?
- Are both TPM and RPM limited at the model gateway, and what happens when a cap is hit?
- How are tool payloads trimmed before they enter the context?
- What is the cost-per-successful-task budget, and who gets the alert?

## 8. Observability and evaluation (LLMOps)

Base metrics, logs, traces, SLO burn alerts, and deploy/test practices are system-design §10 (OpenTelemetry by default). Extend traces with **OpenTelemetry GenAI** semantic conventions (model, tokens, tool spans). Vendor UIs (LangSmith, Arize Phoenix, and similar) are optional backends.

Build evals before widening autonomy: golden sets, component evals (tool selection, args, retrieval), trajectory evals, and end-to-end checks (rubrics plus deterministic assertions). Monitor online feedback and alert on fallback spikes, loop kills, and latency regressions.

**CHECKPOINT**

- Are traces emitted with GenAI-compatible attributes on top of the system-design baseline?
- Do offline evals run in CI, including trajectory and adversarial cases?
- What online signals and alerts detect drift or runaway loops?
- Were evals defined before expanding from workflow to autonomous agent?

## Deliverable shape

```text
System: <name and boundary>
system-design baseline: <link or summary> (blockers: none | list)
Pattern: single-call | workflow | agent (+ why simpler failed)
Checkpoints:
  1 Requirements ... Pass|Fail|N/A - <evidence>
  2 Orchestration ...
  ...
Gaps (risk order):
  1. <gap> - <impact> - <fix>
Next actions: <one or two concrete steps>
```
