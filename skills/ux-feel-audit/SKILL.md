---
name: ux-feel-audit
description: Use when auditing or fixing interaction feel on existing screens, flows, or components (motion, feedback, Fitts, Hick, Doherty).
metadata:
  tags: "design, ux, frontend"
---

# UX feel audit

Framework-agnostic audit-and-patch workflow for existing UI. Encode 10 UX/UI laws as Pass / Fix / N/A findings with `file:line` evidence, then patch the highest-impact feel issues first.

Detailed Before/After rubric, timing matrix, and implementation notes: [references/patterns-and-rubric.md](references/patterns-and-rubric.md).

## The 10 laws (quick map)

**Motion & feedback (1-7)**

1. **Pulse to confirm:** Completion gets a check (or equivalent) plus a subtle pulse, not an abrupt state swap.
2. **Expand the same element:** Morph or expand the same object (shared layout / continuity), not a disconnected swap.
3. **Crossfade icons with scale + blur:** Icon state changes use a short scale + blur crossfade, not a hard cut.
4. **Rubber-band past bounds:** Scroll, drag, and edges softly resist past bounds and spring back, not a dead hard stop.
5. **Reveal with masks:** High-value entrances use clip-path / mask reveals, not plain opacity fades alone.
6. **Stage the focus:** Modals, popovers, and focal states dim or step back surrounding context so one element leads.
7. **Frequency of use (restraint):** The more often an action runs, the less it should animate. High-frequency daily controls must feel instant.

**Ergonomics & perceived speed (8-10)**

8. **Fitts's law:** Primary and frequent targets are large and close to cursor or thumb zone.
9. **Hick's law:** Cut simultaneous choices to a scannable few (group, progressively disclose, or smart default).
10. **Doherty threshold (<400ms):** Respond under 400ms with pressed states, optimistic updates, or instant skeletons/streaming. Never freeze waiting on the server.

## Step 1: Scope & baseline

1. Name the target: screen, flow, or component(s). List the concrete interactions in scope (click, submit, toggle, drag, open/close, navigate, load).
2. Classify each interaction's usage frequency:
   - **Rare / celebratory:** success confirmations, first-run reveals, purchase complete.
   - **Occasional:** open modal, expand panel, switch major view.
   - **High-frequency / repeated:** typing, toggles, tabs, list selection, keyboard shortcuts, scroll.
3. Note the repo's existing styling and motion stack (CSS variables, design tokens, WAAPI, View Transitions, spring lib, platform APIs). Prefer that stack. Do not introduce a new animation library unless the user asks.
4. Gather evidence: read the real code paths. Use live UI, screenshots, or recordings when available. Never invent findings.

## Step 2: 10-law audit

Inspect code (and live UI if available). Produce one concise table covering all 10 laws:

| Law | Status | Evidence | Notes |
| --- | --- | --- | --- |
| 1 Pulse to confirm | Pass / Fix / N/A | `path:line` | short observation |
| 2 Expand same element | ... | ... | ... |
| ... | ... | ... | ... |
| 10 Doherty <400ms | ... | ... | ... |

Rules:

- **Pass:** behavior matches the law; cite evidence.
- **Fix:** concrete gap; cite `file:line` (or screenshot path) that proves it. Never invent.
- **N/A:** interaction type does not apply (e.g. no icons in scope for Law 3); one-line reason.
- If you cannot find evidence, mark **Fix** only when the absence itself is the problem (e.g. no pressed state on a primary button), or mark **N/A** / ask when scope is unclear. Do not guess.

## Step 3: Prioritize top fixes

Rank by user impact. Fix in this order unless evidence clearly says otherwise:

1. **Doherty (<400ms)** freezes, missing pressed/optimistic feedback, blank waits.
2. **Hick's law** choice overload that slows decisions.
3. **Fitts's law** tiny or distant primary/frequent targets.
4. **Law 7 violations:** cinematic motion on high-frequency controls (strip or shorten first).
5. Only then add or refine decorative micro-interactions (Laws 1-6) on rare/occasional moments.

Ship a short prioritized list (top 3-5) before coding. Prefer fewer high-impact patches over animation soup.

## Step 4: Implement with guardrails

Patch the top fixes using the repo's existing styling/motion stack. Every change must satisfy:

| Guardrail | Requirement |
| --- | --- |
| Law 7 restraint | High-frequency controls: 0ms or <=80ms snap. Strip or shorten anything longer. |
| `prefers-reduced-motion` | Provide instant or opacity-safe fallbacks. Never leave motion-only feedback as the only signal. |
| Compositor-friendly | Animate transform, opacity, and clip-path (or platform equivalents). Avoid layout-thrashing animations (width/height/top/left thrash). |
| Real perceived speed | Optimistic UI with rollback, pressed states, skeletons, or streaming. Never fake artificial delays to "feel" animated. |

Implementation notes (keep framework-agnostic):

- Prefer CSS transitions/animations, WAAPI, View Transitions, or platform springs already in the project.
- Shared-element continuity (Law 2): same component instance or explicit shared-element / layout transition APIs, not mount-A / unmount-B swaps.
- Icon crossfades (Law 3): overlapping old/new with short scale + blur; honor reduced motion with instant swap or opacity-only.
- Focus staging (Law 6): dim backdrop or step back siblings; keep keyboard focus trapped correctly and restore focus on close.
- Fitts / Hick: enlarge hit targets, move frequent actions into thumb/cursor zones, collapse secondary choices behind progressive disclosure or defaults.

Pull timing and Before/After patterns from [references/patterns-and-rubric.md](references/patterns-and-rubric.md).

## Step 5: Verify

1. Re-run project gates that apply (typecheck, lint, unit/UI tests). Record commands and results.
2. Re-check each patched interaction against the audit table (status should move Fix -> Pass, or stay N/A with reason).
3. Reduced-motion check: enable `prefers-reduced-motion: reduce` (or platform equivalent) and confirm fallbacks still communicate state.
4. Report before/after cleanly:

```text
Scope: <screen / flow / components>
Frequency map: <rare | occasional | high-freq per interaction>
Audit: <Pass / Fix / N/A counts>
Patched: <top fixes with file paths>
Gates: <commands + results>
Reduced motion: <pass / gaps>
Before -> After: <one line per fix>
```

## Anti-patterns

Do not ship these:

- **Animation soup (Law 7):** tabs, toggles, keystrokes, or scroll dressed in long springs or blur.
- **Layout thrash:** animating width, height, top, left, or large reflows every frame when transform/clip-path would do.
- **Fake loading delays:** intentional waits or spinners added only to showcase motion while work is already done.
- **Decorative blur on text:** blur that hurts readability during or after transitions.
- **Broken focus while staging:** dimming context but losing focus order, skip links, Escape-to-close, or focus restore.

## Session output

Always leave the user with: the audit table, the prioritized fix list, what you patched, verification results, and open N/A or human-taste items you did not invent away.
