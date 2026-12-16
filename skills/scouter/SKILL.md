---
name: scouter
description: Use when chasing a large metric gain and you need a measured baseline, target, and verified loop.
metadata:
  related_skills: over-9000
---

# Scouter

Like a Dragon Ball Z scouter reading a power level: pick the number that matters, set a reading worth saying "it's over 9000!", then climb only with verified gains. Domain-agnostic (code, product, content, ops).

[over-9000](../over-9000/SKILL.md) picks the delusional target; scouter measures and verifies the climb.

## 1. Scan

1. Name the goal in one sentence.
2. Pick the metric(s) that decide success: latency, throughput, bundle or code size, LOC deleted, bug count, test coverage, invariants proven, cost, conversion, or another countable signal tied to the goal.
3. Measure a reproducible **baseline**: command or method, environment, sample size, and noise (range or stdev across repeats).
4. Name **guard metrics** that must not regress: behavior, tests, correctness, safety floors.

If you cannot measure yet, stop and define the measurement before attacking. Never invent a baseline.

## 2. Set the reading to beat

Set a target **10x to 100x** past baseline on the primary metric (the "over 9000" reading). State the unit and direction (higher or lower is better). Keep guard metrics at or better than baseline.

If the user already named a target (including via over-9000), use it. Otherwise propose one and get confirmation before the loop.

## 3. Loop

Each iteration:

1. **Hypothesize** one attack that could move the primary metric without breaking guards.
2. **Attack** that one change (or one tightly scoped batch).
3. **Re-measure** with the same method as the baseline.
4. **Keep** only verified gains. Revert or discard anything that fails guards or fails to beat the prior best on the primary metric (within noise).
5. **Log** the iteration with the number: hypothesis, change, primary reading, multiplier vs baseline, guard status, keep or revert.

Prefer reversible steps. No destructive irreversible actions without user approval.

## 4. Stop rules

Stop at the first of:

- Target hit (primary at or past the reading, guards green).
- Gains plateau (2+ keepable iterations inside noise of the prior best).
- Time box or cycle budget reached.
- Target proven impossible with evidence (measurement, invariant, or external constraint). That is a valid result; report it.

## 5. Report

Use this template (also in [references/report-template.md](references/report-template.md)):

```text
Goal: <one sentence>
Metric: <name, unit, higher|lower is better>
Method: <command/env/sample size/noise>
Baseline: <value>
Target: <value> (<Nx> past baseline)
Achieved: <value> (<Nx> past baseline)
Guards: <each: ok | regressed + evidence>
Evidence: <benchmarks, tests, proofs, links>
Iterations kept / reverted: <n> / <n>
Stop reason: target | plateau | time box | impossible
Next 10x unlock: <what would make the next jump possible>
```

## Rigor

- Same measurement method before and after. Change the method only with a new baseline.
- No cherry-picked runs. Report the full sample or the agreed aggregate (median/p95), not the best single trial.
- No breaking behavior or dropping guards to hit a number.
- Never claim unmeasured wins. "Looks faster" is not a reading.
- Log every iteration number, including failures and reverts.
