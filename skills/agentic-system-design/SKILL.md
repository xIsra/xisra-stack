---
name: agentic-system-design
description: Use when designing or reviewing a system that mixes deterministic services with AI agents.
metadata:
  requires: system-design
  related_skills: prd-review, domain-driven-design
  tags: "engineering, architecture, agents"
---

# Agentic system design

**Consumes:** [system-design](../system-design/SKILL.md) checkpoint ledger + domain brief from [domain-driven-design](../domain-driven-design/SKILL.md) (glossary, bounded contexts, aggregates with invariants, commands and events). PRD from [prd-review](../prd-review/SKILL.md) is recommended upstream input.
**Produces:** Agent spec (see deliverable) per agent, plus checkpoint ledger and ranked gaps.

Design or review a hybrid architecture: deterministic software (APIs, databases, state machines) plus bounded autonomous AI agents (reasoning loops, tool execution, dynamic routing). This skill covers **agent-specific** concerns only. Walk the sections in order. Each section ends in a CHECKPOINT marked by the checkpoint rule below.

**Requires [system-design](../system-design/SKILL.md)** as a design dependency (`metadata.requires`). Nothing in the skills runtime enforces it; you must attach or run that review yourself. Classic distributed-systems topics live there. Do not re-litigate them here; cite that review's section and status.

For the full item-by-item checklist, see [references/checklist.md](references/checklist.md).

**Checkpoint rule:** Pass = every question answered with cited evidence. Fail = any question unanswered or answered no; record fix, owner and severity, then continue. N/A = one-line reason. Do not skip a section.

**Exit rule:** every checkpoint is Pass or N/A, or every Fail has an owner and none is a blocker. Blocker sections: 1, 4, 6.

## Workflow

1. **Baselines.** Attach the system-design ledger and the domain brief (or N/A plain CRUD). An approved PRD is recommended upstream input, not a hard gate. System-design Failures that are blockers still block shipping even if agent sections look green.
2. **Scope the agentic slice.** Name which steps are agentic vs deterministic. Prefer the simplest pattern that works: a single LLM call, then a fixed workflow, then an autonomous agent only when steps cannot be predefined (see Anthropic, *Building effective agents*). Multi-agent only when a single agent with good tools fails evals or context limits.
3. **Walk sections 1-8 in order.** Apply agent-specific checklist items only. Where a concern is already covered by system-design, write `see system-design §N` and move on.
4. **Mark each CHECKPOINT** using the checkpoint rule above.
5. **Output.** A design doc or review that includes the system-design baseline link, domain brief status, pattern chosen, checkpoint ledger, Agent spec block(s), gaps ranked by risk, and next actions.

Do not invent product, vendor, or compliance facts. Treat vendor names below as examples only.

## 1. Requirements and agent boundaries

Separate deterministic steps (owned by system-design) from agentic ones. Add agent NFRs on top of the baseline: TTFT, total task duration, hallucination tolerance, cost-per-task, and HITL triggers.

Set an **autonomy level** per agent or action class: suggest only, act with approval, or act within limits. Design approval gates so the approver sees the **exact action and args**, not the model's summary. Bind approval to those args (hash or idempotency key) so the executed call equals the approved call. Timeout defaults to **deny**. Enforce in the tool layer and log the decision.

Start simple: prove a single LLM call or fixed workflow with evals before granting an agent a reasoning loop.

**CHECKPOINT** (blocker)

- Which steps are deterministic vs agentic, and are the system-design ledger and domain brief attached?
- What are the agent latency, cost-per-task, and completion targets, with numbers?
- What autonomy level applies per action class, and which actions require approval?
- Do approval gates show exact args, bind to a hash/idempotency key, deny on timeout, and enforce in the tool layer?
- Why is a simpler pattern (single call or workflow) insufficient, if an agent is proposed?

## 2. Orchestration and control flow

Pick a control pattern: router/triage, state machine/DAG wrapping agentic loops, or supervisor-worker. Cap iterations. Use **repeat and no-progress detection** (identical or near-identical calls, or no state change across N steps). Expose explicit STOP/FINISH tools. Set per-step LLM plus global agent-workflow timeouts with graceful degradation.

For long runs, use durable execution with checkpoint/resume so a crash does not lose progress (workflow engines such as Temporal are one option). Prefer predefined workflows when the path is known; reserve free-form agents for open-ended tasks. Multi-agent only when a single agent with good tools fails evals or context limits. General dependency timeouts, circuit breakers, and bulkheads stay in system-design §8.

Require a **global kill switch** and **per-tool disable flags**. Provide undo or compensation for side effects. Use dry-run or plan-then-execute for destructive tools. Classify failures: tool error, bad args, loop, injection, stale context, partial completion, provider outage. When a budget is exhausted, hand off to a human with state preserved.

**CHECKPOINT**

- Which orchestration pattern is selected, and what wraps the agentic loop?
- What are max_iterations, per-step LLM timeout, and global agent-workflow timeout?
- How do loops halt (repeat and no-progress detection and explicit termination)?
- Can a mid-run failure resume from a durable checkpoint, and do kill switch / per-tool disables / compensation / dry-run exist?
- What happens when a budget is exhausted?

## 3. Memory and context management

Cover agent short-term session/thread state, pruning/summarization, and long-term semantic (RAG), episodic, and procedural memory. Keep one source of truth with deterministic services (no races). Store and cache topology for those backends is system-design §5-§6.

Apply context engineering: just-in-time retrieval via lightweight references; compact or clear stale tool results; isolate sub-agent contexts and return distilled summaries to the parent.

Treat **memory writes as a poisoning vector**: validate writes, isolate per user, and set retention limits and a deletion path.

**CHECKPOINT**

- Where does agent session state live, and how is the context window budgeted?
- What is retrieved just-in-time vs preloaded, and how is compaction triggered?
- How do agents and deterministic services share state without races?
- Do sub-agents get isolated context and return summaries only?
- How are memory writes validated, isolated per user, with retention limits and a deletion path?

## 4. Tooling and action execution

Expose tools as **domain commands** from the DDD brief, named in the ubiquitous language (for example `invoice.markAsPaid`). Never raw SQL, generic CRUD, or field setters. Enforce invariants in the aggregate **outside** the model.

Design strict tool schemas (JSON Schema / Pydantic), keep tools per agent small (under 10-15), require idempotency keys on mutating **tool** calls, return LLM-readable errors (not stack traces), and sandbox generated code/shell. Generic HTTP retries and API Idempotency-Key headers are system-design §2 and §8.

Prefer MCP (or equivalent) for tool integration. Pin tool and server versions and review description diffs (a changed description is a prompt change). Carry per-tool metadata (read-only, destructive, idempotent hints, owner); server annotations are untrusted. Validate server-side. Use scoped OAuth for remote servers. Add contract tests per tool (schema, error shape, idempotency replay). Treat tool descriptions and outputs as untrusted (tool-poisoning risk). Watch the lethal trifecta: private data + untrusted content + an exfiltration channel.

Kill switch, per-tool disable, compensation and dry-run: see section 2.

**CHECKPOINT** (blocker)

- Does every mutating tool map to one domain command, with invariants enforced outside the model?
- Are schemas strict, tool counts bounded, and mutating tool calls idempotent?
- Are errors LLM-readable, and is untrusted code sandboxed?
- Are MCP/tool servers version-pinned, allowlisted, contract-tested, and their outputs treated as untrusted?
- Does any agent hold the lethal trifecta, and if so, what breaks that triangle?

## 5. Model serving and agent runtime

Wire agents into the async and streaming plane designed in system-design §2 and §7 (queues/streams for long work; SSE/WebSockets for tokens and tool progress). Add a model gateway for routing and failover: small fast models for classification/extraction, frontier models for planning; multi-provider failover on 429s and outages.

**Model pinning:** pin exact **snapshot IDs**, not aliases. Record model, prompt, and tool-schema versions on every trace and eval run. Changes go through offline evals with a rollback path. Track provider deprecations.

Use **prompt (prefix) caching** for static instructions and large docs, and **semantic caching** for repetitive queries. Generic CDN/app cache layers stay in system-design §6.

**Identity:** Acting for a user: intersection of agent scope and user scope (on-behalf-of token). Autonomous runs: dedicated least-privilege identity. Rotate and revoke on session end or HITL denial. Never a shared long-lived admin key.

**CHECKPOINT**

- How do agent runs attach to the baseline async and streaming paths?
- How are models routed, and are snapshot IDs pinned (not aliases) with versions on every trace/eval?
- What is the rollback path when model, prompt, or tool schema changes, and how are deprecations tracked?
- What is prompt- vs semantic-cached, and what must never be cached?
- Is identity on-behalf-of (user intersection) or dedicated least-privilege for autonomous runs?

## 6. Guardrails, security and governance

Baseline AuthN/AuthZ, TLS, secrets, WAF, and compliance are system-design §9. Here: defend against direct and indirect prompt injection. Tool, retrieved, and sub-agent output is **data, never instructions**; mark untrusted spans. Apply the **Rule of Two**: a session gets at most two of untrusted input, sensitive data, external state change or exfiltration; otherwise require approval or split agents (cite OWASP Top 10 for Agentic Applications 2026). Maintain an egress allowlist; do not render model-supplied URLs or images to untrusted viewers. Include an injection test set in evals.

Redact sensitive data per PRD classification before external LLM calls. Validate structured outputs via provider structured outputs or constrained decoding (Outlines), or validate-and-retry (Instructor).

Approval gates (see section 1): approver sees exact action and args; approval bound to args hash/idempotency key; timeout denies; enforced in the tool layer; decision logged.

**Identity** (mirror section 5): Acting for a user: intersection of agent scope and user scope (on-behalf-of). Autonomous runs: dedicated least-privilege identity. Separate read/write tools.

Keep immutable audit logs of prompts, tool calls, args, responses, and human approvals, with **retention limits**, **PII redaction**, and a **deletion path**.

**CHECKPOINT** (blocker)

- How is prompt injection handled for user, tool, retrieved, and sub-agent content (data not instructions, Rule of Two, egress allowlist, injection evals)?
- Where is sensitive data (per PRD classification) redacted, and how is structured output validated?
- Do approval gates bind exact args, deny on timeout, and run in the tool layer with a logged decision?
- Is identity on-behalf-of vs dedicated least-privilege correct, with read/write tool separation?
- Do audit logs exist with retention, redaction, and a deletion path?

## 7. Agent cost and model rate limits

API-gateway rate limits and platform FinOps are system-design §1-§2. Here set hard **token/dollar** caps per user, session, and workflow; rate-limit **TPM and RPM** at the model gateway; strip HTML/boilerplate from tool payloads before they enter context; track cost per successful task, not only per token. Budget exhausted means hand off to a human with state preserved (section 2).

**CHECKPOINT**

- What are the hard token/dollar caps per user, session, and workflow?
- Are both TPM and RPM limited at the model gateway, and what happens when a cap is hit?
- How are tool payloads trimmed before they enter the context?
- What is the cost-per-successful-task budget, and who gets the alert?

## 8. Observability and evaluation (LLMOps)

Base metrics, logs, traces, SLO burn alerts, and deploy/test practices are system-design §10 (OpenTelemetry by default). Extend traces with **OpenTelemetry GenAI** semantic conventions (model, tokens, tool spans). Record pinned model snapshot ID, prompt version, and tool-schema version on every span and eval run. Vendor UIs (LangSmith, Arize Phoenix, and similar) are optional backends.

**Evals:** golden sets from real traces, failures, and adversarial cases, versioned. Run N times per case and report pass rate. Calibrate LLM judges against human labels; prefer deterministic assertions. CI gate with numeric thresholds and zero regression on safety cases. Every incident becomes an eval case. Include injection cases (section 6). Build evals before widening autonomy.

Monitor online feedback and alert on fallback spikes, loop kills, and latency regressions.

**CHECKPOINT**

- Are traces emitted with GenAI attributes plus pinned model/prompt/tool-schema versions?
- Do offline evals use versioned golden sets from real/adversarial cases, run N times with pass rates, and gate CI with numeric thresholds and zero safety regressions?
- Are LLM judges calibrated, with deterministic assertions preferred?
- What online signals and alerts detect drift or runaway loops?
- Does every incident become an eval case, and were evals defined before expanding autonomy?

## Deliverable shape

```text
System: <name and boundary>
system-design baseline: <link or summary> (blockers: none | list)
Domain brief: attached | N/A (plain CRUD)
Pattern: single-call | workflow | agent (+ why simpler failed)
Agent spec:
  name: <agent>
  purpose: <one line>
  autonomy: suggest-only | act-with-approval | act-within-limits
  tools: <domain command> | scope | approval-class
  memory scope: <session | user | shared> + retention
  budgets: iterations | tokens | dollars | wall-clock
  eval suite: <link + thresholds>
  pinned model: <provider/snapshot-id>
  kill switch: <global + per-tool flags>
Checkpoints:
  1 Requirements ... Pass|Fail|N/A: <evidence>
  2 Orchestration ...
  ...
Gaps (risk order):
  1. <gap>: <impact>: <fix> | owner | severity
Next actions: <one or two concrete steps>
```
