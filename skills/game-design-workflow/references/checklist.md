# Game design workflow checklist

Full item list for [SKILL.md](../SKILL.md). Genre-agnostic and engine-agnostic.

Mark each item **Pass**, **Fail**, or **N/A**. Fail needs a concrete fix. N/A needs a one-line reason. Every Pass needs **Evidence**: a real run, capture, test output, profiler number, playthrough note, or named human sign-off. Agent self-report alone is never evidence.

## 1. Setup & Constraints

- Proven base chosen (kit, template, prior prototype, or starter) instead of a blank unknown stack.
- Director familiarity: the human can steer the agent when it gets lost in this base.
- Engine locked and recorded.
- Language / scripting stack locked and recorded.
- Headless or automation tooling locked (or explicitly deferred with reason).
- Budget locked: AI usage, assets, and time, with a checkable ceiling.

**Evidence:** named base + constraint log (engine, language, tooling, budget). Fail if any lock is missing without N/A reason.

## 2. Foundations

- Compatibility, formats, rigs, and pipelines done the proper way (not a shortcut that will block later content).
- Foundation changes leave zero visible regressions in already-verified slices.
- Foundations verified with a real run or automated gate, not chat claims.

**Evidence:** run log or test pass after the foundation change; before/after note if a regression was possible. Fail on shortcut-with-known-debt unless the director explicitly accepts and tracks it.

## 3. Core Player & Mechanic Feel

- Core player verbs exist and are reachable in a playable build.
- Interaction and timing verified precisely (input → response matches the intended feel window).
- Human feel check: a human played it and signed off fun / control quality for this slice.

**Evidence:** playable build + capture or play notes + named human feel sign-off. Fail if only the agent claims it "feels fine."

## 4. Agent Claims & Evidence Gate

- Every item marked "done" has a backing run, capture, test, or playthrough.
- Attempt history kept for the current slice (tries, failures, what changed).
- Partial features listed as open; none quietly marked done to clear the list.
- Unverified claims reclassified as open or routed to verification / human gate.

**Evidence:** claim → proof map for the session. Fail any "done" without proof.

## 5. Signature Features & Reuse

- Signature / depth features sit on top of a verified core, not instead of it.
- Reuse checked before custom build (prior systems, assets, patterns in the project or base).
- Integration scope checked: the feature does not balloon past the slice budget.

**Evidence:** short reuse decision + scoped slice definition + run proving the feature. Fail if custom work duplicated an available option without reason, or scope exploded.

## 6. Art Direction, Style & Sourcing

- Concept / art direction references locked before UI work.
- Style consistency checked across new assets against those references.
- Licenses and sourcing recorded for third-party assets.

**Evidence:** reference set + asset list with source/license + human taste note when visuals change materially. Fail if UI or final art leads without references.

## 7. World & Performance

- Blockout approved by a human before art pass.
- Detail pass checked against flatness / emptiness (not just "meshes exist").
- Frame rate / performance at the locked target on the agreed hardware or profile.
- Lighting and interactivity verified in a real run of the space.

**Evidence:** blockout sign-off, then art-pass capture; profiler or frame-time numbers at target. Fail if art pass started without blockout approval, or perf is below target.

## 8. Audio

- Every music track selected or approved by a human who listened.
- Every sound effect selected or approved by a human who listened.
- No audio marked done on agent claim alone (agents cannot hear).

**Evidence:** named human listener + what they approved. Fail any audio "done" without a human listen.

## 9. UI & Meta Systems

- HUD / critical UI verified in play (readable, correct state).
- Menus navigable end-to-end in a real run.
- Save / load verified (round-trip: save, quit or reload, restore expected state).
- Settings verified (each exposed setting changes the intended behavior).

**Evidence:** run or capture per system; save/load round-trip notes. Fail on untested menus, saves, or settings.

## 10. Climax / Endgame & Difficulty

- Climax / endgame encounter (or genre equivalent) reviewed by play, not by description.
- Broken concepts scrapped or redesigned, not patched into a bad shape.
- Human difficulty check: a human played and judged pacing / challenge.

**Evidence:** playthrough notes + human difficulty sign-off. Fail if endgame exists only as unimplemented design text, or a dead concept was papered over.

## 11. Release Readiness

- Known bugs listed honestly (severity, severity, repro).
- Honest verdict of remaining work (what blocks release vs polish).
- Automated playtest run if tooling is available (functional bugs only).
- Human playtest complete for feel, taste, audio, and difficulty.
- Release decision is a human call backed by the evidence above.

**Evidence:** bug list + remaining-work verdict + automated report (or N/A) + named human playtest sign-off. Fail on "ready" without human playtest or with hidden known blockers.
