# Patterns and rubric

Companion to [SKILL.md](../SKILL.md). Use this for detailed Pass / Fix criteria, timing, and framework-agnostic implementation notes. Keep `SKILL.md` as the workflow; load this when auditing or patching.

## Motion-frequency matrix

Match duration and expression to how often the user hits the control.

| Frequency | Examples | Duration | Character |
| --- | --- | --- | --- |
| High-frequency / repeated | typing caret, toggles, tabs, list row select, keyboard shortcuts, scroll | 0ms or <=80ms | Snap. Instant pressed state. No blur, no mask theater. |
| Occasional | open/close modal, expand panel, switch major view, drag-reorder settle | 150-250ms | Crisp ease or short spring. One clear motion. |
| Rare / celebratory | submit success, purchase complete, first-run feature reveal | 250-400ms | Expressive pulse, mask reveal, or shared-element expand. Still under Doherty for *response start*. |

Rules of thumb:

- Response *start* (pressed, optimistic, skeleton) must begin well under 400ms even when the celebratory flourish runs longer afterward.
- If unsure between two buckets, choose the faster one (Law 7).
- Reduced motion: collapse to 0ms or a short opacity fade; keep semantic state changes (check icon, label, disabled) intact.

## Before / After audit rubric (all 10 laws)

For each law: mark **Pass**, **Fix**, or **N/A**. Every Pass/Fix needs evidence (`file:line`, screenshot, or capture). N/A needs a one-line reason.

### 1. Pulse to confirm

| | |
| --- | --- |
| **Before (Fix)** | Success flips label or icon with no confirmation beat; user doubts whether it landed. |
| **After (Pass)** | Completion shows a clear check (or equivalent) plus a subtle scale/opacity pulse on the same control or adjacent confirm affordance. |
| **N/A** | No completion or success state in scope. |
| **Patch hints** | On success: set confirmed state immediately, run a short pulse (scale 1 -> 1.04 -> 1 or opacity breath) in the rare/confirm timing band. Keep the check visible after the pulse. |

### 2. Expand the same element

| | |
| --- | --- |
| **Before (Fix)** | Source control vanishes; a disconnected panel/modal appears elsewhere with no continuity. |
| **After (Pass)** | The same visual object morphs or expands (shared layout / shared element / continuous geometry) into the open state. |
| **N/A** | Open state is a full-route navigation where shared-element APIs are unavailable and continuity is handled by page transition standards already in the app. |
| **Patch hints** | Prefer one component with open/closed layout; or platform shared-element / View Transitions keyed to the same identity. Avoid mount-A / unmount-B hard cuts for the hero object. |

### 3. Crossfade icons with scale + blur

| | |
| --- | --- |
| **Before (Fix)** | Icons hard-swap in one frame (play/pause, menu/close, sun/moon) with a visible pop. |
| **After (Pass)** | Old and new crossfade with subtle scale + blur over a short occasional duration. |
| **N/A** | No icon state changes in scope; or icons are pure decoration without state. |
| **Patch hints** | Stack two icons; fade/scale/blur outgoing down while incoming comes up. High-frequency icon flips (e.g. every keypress) skip blur and stay at snap timing (Law 7). Reduced motion: opacity-only or instant swap. |

### 4. Rubber-band past bounds

| | |
| --- | --- |
| **Before (Fix)** | Scroll or drag hits a dead hard stop; no resistance or rebound. |
| **After (Pass)** | Past-bounds movement softly resists and springs back (platform rubber-banding, overscroll-behavior + custom spring, or drag elastic). |
| **N/A** | No scroll/drag/edge interaction; or platform already provides acceptable rubber-banding and custom override would fight the OS. |
| **Patch hints** | Prefer native overscroll / UIScrollView bounce / equivalent. Custom drags: map overflow with diminishing returns, then spring to bound. Do not disable OS rubber-banding without a better replacement. |

### 5. Reveal with masks

| | |
| --- | --- |
| **Before (Fix)** | High-value entrance is only `opacity: 0 -> 1` (or a generic slide) with no shape reveal. |
| **After (Pass)** | Entrance uses clip-path, mask, or wipe that feels intentional for hero content. |
| **N/A** | Entrance is low-value chrome (tooltips, dense data tables) where masks would distract; or reduced-motion path only. |
| **Patch hints** | Animate `clip-path` (inset, polygon) or mask-position. Keep duration in occasional or rare bands. Always pair with a reduced-motion opacity/instant fallback. |

### 6. Stage the focus

| | |
| --- | --- |
| **Before (Fix)** | Modal/popover opens while the full UI stays equally bright and competing; focus is unclear. |
| **After (Pass)** | Surrounding context dims, blurs lightly, or steps back in z/scale so one element leads. |
| **N/A** | No focal overlay or exclusive mode in scope. |
| **Patch hints** | Backdrop scrim, inert/aria-modal, focus trap, Escape closes, focus restore on dismiss. Keep dimming modest; do not obscure required context. Keyboard and screen-reader paths must still work. |

### 7. Frequency of use (restraint)

| | |
| --- | --- |
| **Before (Fix)** | Tabs, toggles, typing-adjacent UI, or repeated selects run 200ms+ springs, blur, or masks every time. |
| **After (Pass)** | High-frequency actions use 0-80ms snap (or no animation). Expressive motion reserved for occasional/rare. |
| **N/A** | Scope has only rare interactions. |
| **Patch hints** | Strip transition classes from repeated controls; gate flourishes behind success/first-run flags. When one component serves both frequencies, branch on context. |

### 8. Fitts's law

| | |
| --- | --- |
| **Before (Fix)** | Primary or frequent targets are small, crowded, or far from cursor/thumb zone (e.g. tiny corner hit areas on mobile). |
| **After (Pass)** | Primary/frequent targets are large enough and placed near the likely pointer or thumb zone; spacing reduces mis-taps. |
| **N/A** | No pointer/touch targets in scope (e.g. pure read-only visualization with no interaction). |
| **Patch hints** | Increase hit area (padding/min size), move primary CTA toward easy reach, keep destructive actions clearly separated. Respect platform HIG minimum sizes when present. |

### 9. Hick's law

| | |
| --- | --- |
| **Before (Fix)** | Many equal-weight choices shown at once; decision time climbs. |
| **After (Pass)** | Choices are grouped, progressively disclosed, or reduced via a smart default so the user scans a few options. |
| **N/A** | Expert surfaces where showing many options at once is required and expected (power-user grids), and defaults are already sensible. |
| **Patch hints** | Default the common path; nest advanced options; use stepped flows; visually demote secondary actions. Do not hide critical legal/safety choices. |

### 10. Doherty threshold (<400ms)

| | |
| --- | --- |
| **Before (Fix)** | Click/tap freezes the UI with no pressed state, optimistic update, or skeleton while the server works. |
| **After (Pass)** | Interaction responds under 400ms: immediate pressed/active state, optimistic UI with rollback, streaming, or instant skeleton/placeholder. |
| **N/A** | Pure offline synchronous UI with no async gap (still verify pressed feedback exists where expected). |
| **Patch hints** | Never add fake delay. Show progress for long jobs after immediate acknowledgment. Disable double-submit without looking stuck. Rollback or error toast if optimistic update fails. |

## Framework-agnostic implementation notes

These patterns map to web and native without locking a library.

### CSS / WAAPI / View Transitions (web)

- **Transitions:** `transition` on `transform`, `opacity`, `clip-path`, `filter` (use blur sparingly, never as the only text affordance).
- **WAAPI:** `element.animate([...], { duration, easing, fill })` for one-off pulses and icon crossfades; cancel on reduced motion.
- **View Transitions:** `document.startViewTransition` (or framework wrappers) for shared-element continuity (Law 2). Name transitions so the same identity morphs.
- **Clip-path reveals:** animate `clip-path: inset(0 0 100% 0)` -> `inset(0 0 0 0)` (or polygon wipes) for Law 5.
- **Overscroll:** prefer CSS `overscroll-behavior` plus native browser rubber-banding; custom only when the platform does not provide it.

### Springs and native motion

- Use the project's existing spring (CSS spring, Reanimated, SwiftUI `spring`, Compose animation APIs, etc.).
- Occasional: snappy damping. Rare: slightly more travel. High-frequency: no spring, or imperceptible snap.
- Match platform conventions when shipping native UI so feel stays coherent with the OS.

### Optimistic UI and <400ms

```text
User acts
  -> immediate local pressed / pending / optimistic state (<400ms start)
  -> request in flight
  -> confirm (pulse if rare/occasional success) OR rollback + error
```

- Skeletons and streaming content beat spinners for first paint of expected structure.
- Do not block the whole tree when one region can acknowledge locally.

### `prefers-reduced-motion` pattern

Provide a single project-consistent gate. Conceptual shape (adapt to CSS, JS, or native accessibility settings):

```css
@media (prefers-reduced-motion: reduce) {
  .motion-pulse,
  .motion-mask,
  .motion-icon-blur {
    animation: none !important;
    transition: none !important;
  }

  .motion-fade-safe {
    transition: opacity 120ms linear;
  }
}
```

```js
const reduce =
  typeof matchMedia === "function" &&
  matchMedia("(prefers-reduced-motion: reduce)").matches;

if (reduce) {
  // instant state swap or opacity-only; keep semantic icons/labels
} else {
  // expressive pulse / mask / crossfade
}
```

Native: honor iOS Reduce Motion, Android animator duration scale, and equivalent desktop settings. Semantic success/error state must never depend on motion alone.

### What not to animate

- Layout properties every frame (`width`, `height`, `top`, `left`, `margin`) when a transform or clip-path can express the same idea.
- Long blur on body text or data digits.
- Repeated springs on tab bars, toggle rows, or character input chrome.

## Evidence checklist (copy into audits)

```text
[ ] Scope named; interactions listed
[ ] Frequency classified per interaction
[ ] All 10 laws marked Pass / Fix / N/A with evidence
[ ] Priority order: Doherty -> Hick -> Fitts -> Law 7 strip -> decorative 1-6
[ ] Patches use existing motion stack
[ ] prefers-reduced-motion (or platform) verified
[ ] No fake delays; no layout thrash; focus staging still accessible
[ ] Gates run; before/after reported
```
