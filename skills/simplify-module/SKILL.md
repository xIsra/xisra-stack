---
name: simplify-module
description: Use when simplifying, cleaning up, or refactoring existing code without changing its behavior.
metadata:
  tags: "engineering, refactoring"
---

# Simplify module

Make a module smaller and clearer while every observable behavior stays identical: public names and signatures, return values, output text, error types and messages, exit codes, side effects. Skip it for features, bug fixes, and upgrades.

## Baseline

1. Find the gates: build or type-check, lint, tests. Run each, twice for tests. Record the commands, results, and the module's non-blank line count.
2. **Red baseline:** stop and report the failing command and its output. Never edit a failing test or unrelated code to get green. Continue only if the user allows; then record the exact failing tests, and a cycle passes only if that set does not grow.
3. **Flaky test** (result differs between the two runs): record it, leave it out of pass/fail, report it.
4. **No tests:** write characterization tests before the first change. **No lint or build:** tests are the only gate; say so.

## Backlog

List candidate changes. Each cycle takes the one that removes the most lines, branches, or nesting levels within the cycle limit. Safety comes from tests and gates, not from picking the smallest change.

- Delete dead code: unused private symbols, unreachable branches, stale comments. An export with no in-repo callers may still have outside callers: list it, and delete it only after the user confirms.
- Flatten control flow: guard clauses, early returns, fewer nesting levels.
- Replace a hand-written structure or loop with a standard-library one that keeps every edge case.
- Merge logic repeated 3+ times, or twice at 5+ lines, into a helper with at most 3 parameters and no boolean flag.

Never queue: renames for taste, new classes, interfaces, or layers, style-only rewrites, or anything that changes a public boundary. Behavior that looks like a bug stays; pin it with a test and report it as a question.

## Each cycle

Give each cycle a fresh subagent with only the backlog item, gate commands, and lessons so far. Without subagents, run cycles one after another and keep that state in a git-ignored file such as `.simplify/state.md`; reread it before each cycle instead of relying on memory.

1. **Pin:** if tests miss the inputs, outputs, edge cases, or errors of the code you will touch, add characterization tests, confirm they pass on the unchanged code, and commit them.
2. **Change:** one backlog item, under 100 changed non-test lines; split anything larger. Keep the longer form if the shorter one needs a comment to explain it. If the change adds more non-test lines than it removes, give the reason in the report.
3. **Gate:** run every gate.
   - Pass: commit, and record the line delta.
   - Fail: revert the code change, keep the tests, and record the cause as a lesson. Retry once with a different approach; a second failure marks the item blocked.
   - Without git, copy the files before the change and restore the copies to revert.

Rewrites that look equivalent but are not:

```text
Ruby:   items.sum(&:price) returns 0 for []; the old loop returned nil
C#:     .First() throws on no match; the old loop returned null
Java:   Collectors.toMap throws on duplicate keys; the old loop kept the last
Shell:  unquoting "$file" breaks names with spaces
```

## Stop

Stop at the first of:

- 2 passing cycles in a row each change under 2% of baseline lines and remove no branch or duplicate.
- The backlog holds only items from the never-queue list.
- 10 cycles, unless the user set a budget.

Report: gates before and after, net line change and percent, commits, blocked items with their lessons, and boundary changes or suspected bugs left for the user.
