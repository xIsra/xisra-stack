---
name: over-9000
description: Use when you want delusional moonshot rewrites of a goal, or say 'over 9000' or 'go crazy'.
metadata:
  related_skills: scouter
  tags: "engineering, prompts, performance"
---

# Over 9000

It's over 9000. Take an ordinary ask and rewrite it into wilder targets, then attack the one that is chosen with real measurement. Ambition is delusional. Execution is not.

Companion for measuring and verifying a chosen rewrite: [scouter](../scouter/SKILL.md).

## Trigger

Use this when the user wants maximum ambition, a moonshot pass, says "over 9000" / "go crazy" / "be delusional", or wants to push past a good-enough result.

## Rewrite

1. **Restate** the ordinary ask in one plain sentence.
2. **Generate 3 to 5 delusional rewrites.** Each rewrite has:
   - **Axis** (which dimension stretches)
   - **Wild target** (10x to 100x beyond the obvious, named with a number or clear bar)
   - **Verify** (how success is checked: benchmark, test suite, proof, counterexample hunt, metric)

Prefer the canonical templates below. Adapt them to the domain (code, product, content, ops). Add other axes only when they fit the ask.

### Canonical templates

| Axis | Pattern | Verify |
| --- | --- | --- |
| Performance | Make this 100x faster | Same inputs, timed before/after; behavior unchanged |
| Subtraction | Delete half the surface without breaking anything | Size or count baseline; gates stay green |
| Exhaustive memory | Turn every past bug fix into a property or regression test | Each historical bug has a failing-then-passing check |
| Total correctness | Find all implicit invariants; prove them or find counterexamples | Proof, model check, or a concrete counterexample |
| Cost | Cut cost 10x to 100x at same outcome | Unit cost or spend baseline with the same quality bar |
| Reliability | Make failure 100x rarer (or recover 100x faster) | Error rate, MTTR, or chaos result with a floor that must not break |
| UX | Cut steps, time-to-value, or confusion 10x | Timed task, step count, or measured completion |
| Reach | 10x to 100x the audience or conversion on the same offer | Funnel or reach metric with a named window |

```text
Ordinary: Speed up the report export a bit.
1. Performance | 100x faster export | p95 wall time on a fixed 10k-row fixture
2. Subtraction | Delete half the export code paths | line count + existing export tests green
3. Exhaustive memory | Property test every past export bug | one test per bug from git history
4. Total correctness | Prove export invariants or find a counterexample | invariant list + proof or failing case
```

## Pick

- With the user: present the rewrites, recommend one in one line, wait for the pick.
- Unattended: pick the rewrite with the clearest baseline and verify path, state why in one line, then proceed.

Do not soften the chosen target after picking. Shrink scope only when a guardrail below forces it, and say so.

## Attack

Delusional target, rigorous path:

1. **Baseline** the metric or property the wild target names. If you cannot measure yet, set the smallest instrument that can, then record the number.
2. **Plan** the smallest sequence that could hit the target. Prefer deletion and reuse over new layers.
3. **Iterate** with verification after each meaningful step. Keep tests/gates green. Preserve observable behavior unless the user explicitly allows a behavior change.
4. **Stop** when the target is hit, the budget ends, or the target is provably impossible with evidence.

### Guardrails

- Never break behavior to hit a number. Gates stay green.
- No destructive irreversible actions without explicit user approval.
- Do not invent baselines, speedups, or proof. Unverified claims are failure.
- Proving the target impossible with evidence is a valid result.

## Report

```text
Ordinary ask: ...
Chosen rewrite: <axis> | <wild target>
Baseline: <number or property> (<how measured>)
Achieved: <number or property> (<evidence>)
vs target: hit | partial (<ratio or gap>) | impossible (<evidence>)
Unlock next 10x: <one concrete change or measurement>
```

Partial progress toward a 100x goal counts when the baseline and the result are both measured. Faking the win does not.
