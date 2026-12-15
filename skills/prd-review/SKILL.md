---
name: prd-review
description: Use when writing, reviewing, or checking the readiness of a product requirements document (PRD).
metadata:
  related_skills: system-design, agentic-system-design, domain-driven-design
---

# PRD review

**Consumes:** product brief, research, stakeholder input.
**Produces:** approved PRD + glossary seed + business rules/invariants list + P0 flows. Next recommended skill: [domain-driven-design](../domain-driven-design/SKILL.md), then [system-design](../system-design/SKILL.md), then [agentic-system-design](../agentic-system-design/SKILL.md) only if agents are in scope.

Write or review a product requirements document until it is ready for build. Walk the sections in order. Each section ends in a CHECKPOINT you must pass before moving on.

For the full item-by-item checklist, see [references/checklist.md](references/checklist.md).

**Checkpoint rule:** Pass = every question answered with cited evidence. Fail = any question unanswered or answered no; record fix, owner and severity, then continue. N/A = one-line reason. Do not skip a section.

**Exit rule:** every checkpoint is Pass or N/A, or every Fail has an owner and none is a blocker. Blocker sections: 3, 5, 9.

## Workflow

1. **Scope.** Name the product change, audience, and whether this is a new PRD, a readiness check, or a review of an existing draft. Prefer an Approved status only after the exit rule is met.
2. **Walk sections 1-9 in order.** Apply checklist items, record evidence (links, quotes, metrics, or "missing"), and keep a decision log for choices that close open questions.
3. **Mark each CHECKPOINT** using the checkpoint rule above.
4. **Chain next.** Once the PRD is Approved, [domain-driven-design](../domain-driven-design/SKILL.md) is the recommended next step to produce a domain brief (glossary, bounded contexts, aggregates with invariants, commands and events). Then [system-design](../system-design/SKILL.md) consumes the PRD + domain brief. [agentic-system-design](../agentic-system-design/SKILL.md) follows only if agents are in scope. Soft recommendations, not hard gates inside this skill.
5. **Output.** A readiness report or revised PRD that includes: checkpoint ledger, glossary seed, business rules/invariants list, P0 flows, gaps ranked by risk (user harm and launch blockers first), open questions with owner and due date, kill/success thresholds, and sign-off status.

Do not invent research, metrics, stakeholder names, or compliance facts. Leave marked placeholders such as `[baseline TBD]` when data is missing.

## 1. Document metadata and alignment

Require a clear title, version, and last-updated date. Name owners and stakeholders (PM, Tech Lead, Design Lead, key stakeholders). Roles may be combined. Name who covers each, or mark N/A with a reason. Set status: Draft, In Review, or Approved. Link related epics/tickets, designs, and architecture docs. Keep a short decision log of material product choices.

**CHECKPOINT**

- Are title, version, and last-updated date present and current?
- Are PM, Tech Lead, Design Lead, and key stakeholders named (combined roles allowed with who covers each, or N/A with reason)?
- Is status accurate, and are related links reachable?
- Is there a decision log entry for each closed material question?

## 2. Problem and opportunity

State the problem in user terms. Name target audience or personas. Back the problem with evidence (feedback, support data, analytics, market research). Tie the work to company or quarterly OKRs. Explicitly say what happens if we do nothing.

**CHECKPOINT**

- Is the problem statement specific and user-centered?
- Who is the audience, and what evidence proves the pain?
- How does this map to current OKRs or strategy?
- What is the cost of doing nothing?

## 3. Goals and success metrics

Write one primary objective. Define success KPIs with **baseline**, **target**, and **measurement window**. Add guardrail metrics that must not degrade. Set kill criteria (when to stop or roll back) and success thresholds (when to expand rollout).

**CHECKPOINT** (blocker)

- Is there a single primary objective?
- Does every success KPI have baseline, target, and window?
- Which guardrail metrics must not get worse?
- What are the kill criteria and success thresholds?

## 4. Scope and boundaries

List in-scope MVP work. List out-of-scope **non-goals** explicitly. Capture future considerations or phase 2 without letting them inflate MVP. Every stakeholder ask that was cut should appear as a non-goal or a dated phase-2 item.

**CHECKPOINT**

- What is in MVP, stated as shippable outcomes?
- What are the explicit non-goals?
- What is deferred to phase 2, with why?
- Would a reader know what not to build?

## 5. User stories and functional requirements

Describe end-to-end user flows. Write stories as "As a..., I want..., so that...". Prioritize P0/P1/P2 (P0 = Must-Have for MVP). Give every requirement testable acceptance criteria (Given/When/Then or equivalent pass/fail). Cover edge cases and error states: empty states, invalid inputs, timeouts, permission errors.

Produce a **glossary seed** (domain nouns and verbs from the PRD), a **business rules/invariants list**, and an explicit list of **P0 flows** for the domain-driven-design handoff.

When AI agents are in scope, also specify: acceptable error rate with an eval acceptance criterion; which actions AI takes with vs without approval; data sensitivity classes; human fallback path.

**CHECKPOINT** (blocker)

- Do the flows cover the MVP end to end, and are P0 flows listed for the domain handoff?
- Are stories prioritized, with P0 clearly Must-Have, and are glossary seed plus invariants listed?
- Does every P0/P1 requirement have testable acceptance criteria?
- Are empty, invalid, timeout, and permission states specified?
- If AI is in scope: error rate/eval criterion, approval split, sensitivity classes, and human fallback stated?

## 6. Design and UX

Link current wireframes or mockups. Cover product copy and localization needs. Require accessibility: keyboard use, screen readers, contrast. Confirm responsiveness across desktop, mobile, and tablet (or justify a single surface).

**CHECKPOINT**

- Are current designs linked and aligned to MVP scope?
- Is copy reviewed, including localization plan if needed?
- Which accessibility checks are required before launch?
- Which viewports are in scope, and which are explicitly out?

## 7. Technical and non-functional requirements

Capture product-level performance and scalability expectations, security and privacy needs (encryption, auth, PII, residency), dependencies (APIs, third parties, cross-team blockers), and analytics/tracking events. Keep this section at product intent.

Chain: after PRD approval comes [domain-driven-design](../domain-driven-design/SKILL.md) (domain brief), then [system-design](../system-design/SKILL.md) (architecture). Add [agentic-system-design](../agentic-system-design/SKILL.md) only when AI agents are involved.

When AI is in scope, restate here: acceptable error rate with eval acceptance criterion; actions with vs without approval; data sensitivity classes; human fallback.

**CHECKPOINT**

- Are performance, security, privacy, and analytics needs stated in product terms?
- Are external and cross-team dependencies named with owners?
- Which tracking events prove the KPIs in section 3?
- Is the chain noted: domain-driven-design, then system-design (and agentic-system-design if needed)?
- If AI is in scope: error rate/eval, approval split, sensitivity classes, human fallback present?

## 8. Launch, rollout and risks

List risks with mitigations. Define rollout: feature flag, internal beta, phased 10% to 100% (or equivalent). Include rollback criteria tied to guardrails and kill thresholds. Cover GTM and support: docs, release notes, support training. Resolve open questions or assign each an owner and due date.

**CHECKPOINT**

- Are top risks listed with mitigations and owners?
- What is the rollout plan, including rollback criteria?
- Are docs, release notes, and support readiness covered?
- Is every open question resolved or owned with a due date?

## 9. Final sign-off

Require explicit approval from Product Lead, Engineering Lead, and Design Lead before status becomes Approved. Roles may be combined. Name who covers each, or mark N/A with a reason. Record name, date, and any conditions. Conditional approvals must list the condition and the owner who clears it.

**CHECKPOINT** (blocker)

- Has Product Lead approved, with date (or combined coverage / N/A with reason)?
- Has Engineering Lead approved, with date (or combined coverage / N/A with reason)?
- Has Design Lead approved, with date (or combined coverage / N/A with reason)?
- Are any conditions listed with owners, or is approval unconditional?

## Deliverable shape

```text
PRD: <title> v<version> (<status>)
Produces: PRD | glossary seed | business rules/invariants | P0 flows
Checkpoints:
  1 Metadata ... Pass|Fail|N/A: <evidence>
  2 Problem ...
  ...
Gaps (risk order):
  1. <gap>: <impact>: <fix> | owner | severity
Open questions: <question> | <owner> | <due date>
Kill / success: <kill criteria> | <success thresholds>
Sign-off: Product / Eng / Design: Approved|Pending|Conditional|N/A
Next: domain-driven-design -> system-design [-> agentic-system-design if agents]
```
