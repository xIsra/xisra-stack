# PRD readiness checklist

Full item list for [SKILL.md](../SKILL.md). Mark each item covered, missing, or N/A with evidence. Do not invent research or metrics.

## 1. Document metadata and alignment

- Title and version with last-updated date.
- Owners and stakeholders: PM, Tech Lead, Design Lead, key stakeholders.
- Status: Draft, In Review, or Approved.
- Related links: epic/tickets, designs, architecture docs.
- Decision log: material product choices with date and rationale.

## 2. Problem and opportunity

- Problem statement in user terms.
- Target audience or personas.
- Evidence and research: feedback, support data, analytics, market research.
- Strategic alignment with company or quarterly OKRs.
- Cost of doing nothing stated explicitly.

## 3. Goals and success metrics

- Primary objective (one sentence).
- Success KPIs with baseline, target, and measurement window.
- Guardrail metrics that must not degrade.
- Kill criteria (stop or roll back) and success thresholds (expand rollout).

## 4. Scope and boundaries

- In-scope MVP as shippable outcomes.
- Out-of-scope non-goals (explicit).
- Future considerations / phase 2, dated and non-blocking for MVP.
- Cut stakeholder asks recorded as non-goals or phase 2.

## 5. User stories and functional requirements

- End-to-end user flows for MVP.
- User stories: As a..., I want..., so that....
- Prioritization: P0 (Must-Have), P1, P2.
- Acceptance criteria: testable pass/fail for every requirement (Given/When/Then or equivalent).
- Edge cases and error states: empty states, invalid inputs, timeouts, permission errors.

## 6. Design and UX

- Wireframes/mockups current and linked.
- Copy and localization plan.
- Accessibility: keyboard, screen readers, contrast.
- Responsiveness across desktop/mobile/tablet, or an explicit single-surface justification.

## 7. Technical and non-functional requirements

- Performance and scalability expectations (product-level).
- Security and privacy: encryption, auth, PII, GDPR (as applicable).
- Dependencies: APIs, third parties, cross-team blockers with owners.
- Analytics and tracking events that prove section 3 KPIs.
- Architecture handoff: [system-design](../../system-design/SKILL.md); add [agentic-system-design](../../agentic-system-design/SKILL.md) when LLM agents are in scope.

## 8. Launch, rollout and risks

- Risks and mitigations with owners.
- Rollout strategy: feature flag, internal beta, phased 10% to 100% (or equivalent).
- Rollback criteria tied to guardrails and kill thresholds.
- GTM and support: docs, release notes, support training.
- Open questions resolved, or each owned with a due date.

## 9. Final sign-off

- Product Lead approved (name, date, conditions if any).
- Engineering Lead approved (name, date, conditions if any).
- Design Lead approved (name, date, conditions if any).
- Status set to Approved only when all three are clear or conditions are tracked.
