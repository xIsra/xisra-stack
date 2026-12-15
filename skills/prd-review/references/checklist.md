# PRD readiness checklist

Full item list for [SKILL.md](../SKILL.md). Mark each item covered, missing, or N/A with evidence. Do not invent research or metrics. IDs are stable (P<section>.<item>).

## 1. Document metadata and alignment

- P1.1 Title and version with last-updated date.
- P1.2 Owners and stakeholders: PM, Tech Lead, Design Lead, key stakeholders. Roles may be combined. Name who covers each, or mark N/A with a reason.
- P1.3 Status: Draft, In Review, or Approved.
- P1.4 Related links: epic/tickets, designs, architecture docs.
- P1.5 Decision log: material product choices with date and rationale.

## 2. Problem and opportunity

- P2.1 Problem statement in user terms.
- P2.2 Target audience or personas.
- P2.3 Evidence and research: feedback, support data, analytics, market research.
- P2.4 Strategic alignment with company or quarterly OKRs.
- P2.5 Cost of doing nothing stated explicitly.

## 3. Goals and success metrics

- P3.1 Primary objective (one sentence).
- P3.2 Success KPIs with baseline, target, and measurement window.
- P3.3 Guardrail metrics that must not degrade.
- P3.4 Kill criteria (stop or roll back) and success thresholds (expand rollout).

## 4. Scope and boundaries

- P4.1 In-scope MVP as shippable outcomes.
- P4.2 Out-of-scope non-goals (explicit).
- P4.3 Future considerations / phase 2, dated and non-blocking for MVP.
- P4.4 Cut stakeholder asks recorded as non-goals or phase 2.

## 5. User stories and functional requirements

- P5.1 End-to-end user flows for MVP.
- P5.2 User stories: As a..., I want..., so that....
- P5.3 Prioritization: P0 (Must-Have), P1, P2.
- P5.4 Acceptance criteria: testable pass/fail for every requirement (Given/When/Then or equivalent).
- P5.5 Edge cases and error states: empty states, invalid inputs, timeouts, permission errors.
- P5.6 Glossary seed (domain nouns and verbs) for domain-driven-design.
- P5.7 Business rules and invariants list for domain-driven-design.
- P5.8 Explicit P0 flows list for the domain handoff.
- P5.9 If AI in scope: acceptable error rate with eval acceptance criterion; actions with vs without approval; data sensitivity classes; human fallback.

## 6. Design and UX

- P6.1 Wireframes/mockups current and linked.
- P6.2 Copy and localization plan.
- P6.3 Accessibility: keyboard, screen readers, contrast.
- P6.4 Responsiveness across desktop/mobile/tablet, or an explicit single-surface justification.

## 7. Technical and non-functional requirements

- P7.1 Performance and scalability expectations (product-level).
- P7.2 Security and privacy: encryption, auth, PII, residency (as applicable).
- P7.3 Dependencies: APIs, third parties, cross-team blockers with owners.
- P7.4 Analytics and tracking events that prove section 3 KPIs.
- P7.5 Chain handoff: [domain-driven-design](../../domain-driven-design/SKILL.md), then [system-design](../../system-design/SKILL.md); add [agentic-system-design](../../agentic-system-design/SKILL.md) when LLM agents are in scope.
- P7.6 If AI in scope: acceptable error rate with eval acceptance criterion; actions with vs without approval; data sensitivity classes; human fallback.

## 8. Launch, rollout and risks

- P8.1 Risks and mitigations with owners.
- P8.2 Rollout strategy: feature flag, internal beta, phased 10% to 100% (or equivalent).
- P8.3 Rollback criteria tied to guardrails and kill thresholds.
- P8.4 GTM and support: docs, release notes, support training.
- P8.5 Open questions resolved, or each owned with a due date.

## 9. Final sign-off

- P9.1 Product Lead approved (name, date, conditions if any). Roles may be combined. Name who covers each, or mark N/A with a reason.
- P9.2 Engineering Lead approved (name, date, conditions if any). Roles may be combined. Name who covers each, or mark N/A with a reason.
- P9.3 Design Lead approved (name, date, conditions if any). Roles may be combined. Name who covers each, or mark N/A with a reason.
- P9.4 Status set to Approved only when all three are clear, combined coverage is named, or conditions are tracked.
