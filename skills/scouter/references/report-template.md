# Scouter report template

Fill this at the end of a scouter loop. Link from [SKILL.md](../SKILL.md). Do not invent readings.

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

## Iteration log (optional detail)

```text
# | Hypothesis | Change | Primary | vs baseline | Guards | Keep?
1 | ...        | ...    | ...     | Nx          | ok     | yes
2 | ...        | ...    | ...     | Nx          | fail   | no (reverted)
```

## Metric ideas (pick what the goal needs)

| Domain | Primary candidates | Typical guards |
| --- | --- | --- |
| Code / perf | latency p50/p95, throughput, CPU, memory | tests green, same behavior |
| Size | bundle bytes, binary size, LOC deleted | features intact, no broken APIs |
| Quality | bug count, flaky tests, coverage, invariants proven | no new defects, CI green |
| Cost | $ per request, infra spend, token spend | SLOs held, correctness |
| Product | conversion, activation, retention | support load, error rate |
| Content / ops | time to publish, cycle time, manual steps | quality bar, compliance |

## Measurement checklist

- [ ] Command or method written down and rerunnable
- [ ] Environment named (machine, build flags, data set)
- [ ] Sample size and aggregate agreed (n, median, p95)
- [ ] Noise recorded (range or stdev)
- [ ] Guards named with pass criteria
- [ ] Baseline taken before first attack
- [ ] Every keep has a re-measure with the same method
