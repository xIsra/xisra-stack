---
name: game-design-workflow
description: Use when starting or continuing any game and you need the next verified move, not a guess.
metadata:
  tags: "engineering, product, game-dev"
---

# Game design workflow

Genre-agnostic, engine-agnostic. For an agent (or human + agent team) starting or continuing a game from any point: diagnose real state, pick one next move, execute in a playable loop, and never treat agent self-report as proof.

For the full Pass / Fail / N/A checklist with evidence rules, see [references/checklist.md](references/checklist.md).

## Proven base first

Do not start from zero when a known working kit exists.

1. Pick a proven base: starter kit, template, prior prototype, or sample the director already understands well enough to steer when the agent gets lost.
2. Lock constraints up front: engine, language, headless or automation tooling, and budget (AI usage, assets, time).
3. A new game diagnoses as "nothing exists" and routes to Setup & base. An existing project diagnoses from evidence, not from memory or chat claims.

## State diagnosis (every session)

Every session starts by diagnosing the real project state. Output exactly one next move.

Inventory:

- What exists on disk and in the build.
- What is **verified with evidence** (real run, capture, test, or playthrough) vs merely **claimed done**.
- Open foundation issues (compatibility, formats, rigs, pipelines done properly, not shortcuts).
- Performance / frame-rate health vs the locked target.
- Open partial features (list honestly; never call them done).
- Pending human sign-offs (feel, taste, audio, difficulty, release).

Rule: anything marked "done" without verifiable evidence counts as **unverified** and routes to verification or a human gate.

Next move (pick one):

| Move | When |
| --- | --- |
| **Advance** | Current slice verified with evidence; human gates for this slice pass; foundations under it are sound. |
| **Iterate** | Slice exists but feel, detail, polish, or bugs fail the gate; keep the concept, tighten the build. |
| **Go back** | Foundation change, shortcut, performance drop, or integration scope broke earlier work; repair the lower layer first. |
| **Scrap and restart** | Core concept is fundamentally broken, not just rough. Distinguish polish debt from a dead concept. |
| **Ask the human** | Feel, taste, audio, difficulty, art direction, or any judgment the agent cannot perceive or prove. |

## Progression map (flexible reference)

Use as a reference order, not a rigid prison. Check foundations before adding content; fixing them early makes later work plug in cleanly.

1. Setup & base
2. Foundations (compatibility, formats, rigs, pipelines done the proper way)
3. Core player & core mechanic feel (verified precisely)
4. Signature & depth features
5. Art direction references before UI
6. Enemies / systems (reuse before building custom)
7. World (blockout approved first, then art pass, detail, performance, lighting, interactivity)
8. Audio, menus, save & settings
9. Climax / endgame encounter
10. Honest review, playtest & release readiness

Skip stages that do not apply to the genre. Do not skip verification for stages you do enter.

## Playable build loop

Every step executes as a vertical slice (or a verifiable foundation milestone when not yet playable):

```text
Pick next slice → Build → Run & capture evidence → Human play gate → Decide
  (Advance | Iterate | Go back | Scrap & restart | Ask the human)
```

- Expect multiple tries per feature. First attempts are messy but recoverable.
- Keep partially finished features listed as open. Never mark them done to clear a list.
- Loop exit for feel, visual detail, and polish is the human's satisfaction judgment, never the agent's.

## Backtrack vs scrap

**Go back** when:

- The agent proposes a shortcut that hurts performance or quality (bring in an expert reference or proper pipeline instead).
- A foundation change causes visible regressions.
- Performance drops below the locked target.
- An integration balloons out of proportion to the slice.

**Scrap and restart** when:

- The core concept itself is fundamentally broken.
- Iteration only papers over a dead idea. Polish cannot rescue a broken concept.

## Director & builder evidence rules

Never trust the agent's self-report of success. "Looks good" or "everything is fine" is not evidence.

Every claim needs concrete proof: build output, screenshot or video, profiler numbers, or a test pass.

Mandatory human gates (agent cannot close these alone):

- Game feel and fun
- Visual taste and art direction
- Anything the agent cannot directly perceive, especially **audio** (music and sound effects must be selected or approved by a human who listened)
- Difficulty balance as experienced by playing
- Honest release verdict

Automated playtesting (when available) catches functional bugs. It never replaces human playtesting for feel and taste.

## Session output

End each session with:

```text
State: <verified facts vs unverified claims>
Open: <partial features, foundation issues, pending human gates>
Evidence: <runs, captures, tests, profiler notes>
Next move: Advance | Iterate | Go back | Scrap & restart | Ask the human
Slice: <one concrete next slice or foundation milestone>
```

Run the relevant sections of [references/checklist.md](references/checklist.md) before calling a stage Pass.

## Sources

Workflow patterns generalized from Clydiie's agent-assisted game-devlog practice (any genre, any engine).
