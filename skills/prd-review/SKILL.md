---
name: prd-review
description: Use when writing, reviewing, or checking the readiness of a product requirements document (PRD).
metadata:
  related_skills: system-design, agentic-system-design, domain-driven-design
---

# PRD review

Write or review a product requirements document until it is ready for build. Walk the sections in order. Each section ends in a CHECKPOINT you must pass before moving on.

For the full item-by-item checklist, see [references/checklist.md](references/checklist.md).

Section 7 (technical and non-functional requirements) should hand off to [system-design](../system-design/SKILL.md) for architecture review, and to [agentic-system-design](../agentic-system-design/SKILL.md) when the product includes LLM agents. Those reviews are recommended follow-ons, not a hard gate inside this skill.

## Workflow

1. **Scope.** Name the product change, audience, and whether this is a new PRD, a readiness check, or a review of an existing draft. Prefer an Approved status only after every checkpoint is Pass or justified N/A.
2. **Walk sections 1-9 in order.** Apply checklist items, record evidence (links, quotes, metrics, or "missing"), and keep a decision log for choices that close open questions.
3. **Mark each CHECKPOINT** as Pass, Fail, or N/A. Fail needs a concrete fix. N/A needs a one-line reason.
4. **Hand off technical depth.** For section 7, summarize product NFRs here, then point architecture work at system-design (and agentic-system-design when agents are in scope).
5. **Domain model next.** Once the PRD is Approved, [domain-driven-design](../domain-driven-design/SKILL.md) is the recommended next step to translate it into a domain model (soft recommendation, not a hard gate).
6. **Output.** A readiness report or revised PRD that includes: checkpoint ledger, gaps ranked by risk (user harm and launch blockers first), open questions with owner and due date, kill/success thresholds, and sign-off status.

Do not invent research, metrics, stakeholder names, or compliance facts. Leave marked placeholders such as `[baseline TBD]` when data is missing.

## 1. Document metadata and alignment

Require a clear title, version, and last-updated date. Name owners and stakeholders (PM, Tech Lead, Design Lead, key stakeholders). Set status: Draft, In Review, or Approved. Link related epics/tickets, designs, and architecture docs. Keep a short decision log of material product choices.

**CHECKPOINT**

- Are title, version, and last-updated date present and current?
- Are PM, Tech Lead, Design Lead, and key stakeholders named?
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

**CHECKPOINT**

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

**CHECKPOINT**

- Do the flows cover the MVP end to end?
- Are stories prioritized, with P0 clearly Must-Have?
- Does every P0/P1 requirement have testable acceptance criteria?
- Are empty, invalid, timeout, and permission states specified?

## 6. Design and UX

Link current wireframes or mockups. Cover product copy and localization needs. Require accessibility: keyboard use, screen readers, contrast. Confirm responsiveness across desktop, mobile, and tablet (or justify a single surface).

**CHECKPOINT**

- Are current designs linked and aligned to MVP scope?
- Is copy reviewed, including localization plan if needed?
- Which accessibility checks are required before launch?
- Which viewports are in scope, and which are explicitly out?

## 7. Technical and non-functional requirements

Capture product-level performance and scalability expectations, security and privacy needs (encryption, auth, PII, GDPR), dependencies (APIs, third parties, cross-team blockers), and analytics/tracking events. Keep this section at product intent; hand architecture detail to [system-design](../system-design/SKILL.md), and to [agentic-system-design](../agentic-system-design/SKILL.md) when AI agents are involved.

**CHECKPOINT**

- Are performance, security, privacy, and analytics needs stated in product terms?
- Are external and cross-team dependencies named with owners?
- Which tracking events prove the KPIs in section 3?
- Is the architecture handoff to system-design (and agentic-system-design if needed) noted?

## 8. Launch, rollout and risks

List risks with mitigations. Define rollout: feature flag, internal beta, phased 10% to 100% (or equivalent). Include rollback criteria tied to guardrails and kill thresholds. Cover GTM and support: docs, release notes, support training. Resolve open questions or assign each an owner and due date.

**CHECKPOINT**

- Are top risks listed with mitigations and owners?
- What is the rollout plan, including rollback criteria?
- Are docs, release notes, and support readiness covered?
- Is every open question resolved or owned with a due date?

## 9. Final sign-off

Require explicit approval from Product Lead, Engineering Lead, and Design Lead before status becomes Approved. Record name, date, and any conditions. Conditional approvals must list the condition and the owner who clears it.

**CHECKPOINT**

- Has Product Lead approved, with date?
- Has Engineering Lead approved, with date?
- Has Design Lead approved, with date?
- Are any conditions listed with owners, or is approval unconditional?

## Deliverable shape

```text
PRD: <title> v<version> (<status>)
Checkpoints:
  1 Metadata ... Pass|Fail|N/A: <evidence>
  2 Problem ...
  ...
Gaps (risk order):
  1. <gap>: <impact>: <fix>
Open questions: <question> | <owner> | <due date>
Kill / success: <kill criteria> | <success thresholds>
Sign-off: Product / Eng / Design: Approved|Pending|Conditional
Architecture handoff: none | system-design | system-design + agentic-system-design
```
