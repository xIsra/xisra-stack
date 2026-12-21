---
name: thumbnail-composer
description: Use when composing blog, YouTube, or social thumbnails in reviewable steps instead of one-shotting a final image.
metadata:
  tags: "media, design, thumbnails"
---

# Thumbnail composer

Never one-shot a thumbnail. Compose it in deliberate, reviewable steps so typography, identity, and layout stay under human control.

Domain-agnostic and harness-agnostic. Works for blog OG cards, YouTube covers, social posts, or any fixed-size promotional image. Prefer project assets and a local `brand-kit.md` over guessing style from old generated covers.

## Core rule

Stop generating finished covers in one prompt. Isolate assets, write a brief, get human approval, assemble three distinct variations, then export and check readability at feed size.

## Capability ladder (pick one tier)

Detect what this session can do, then route. Full playbooks: [references/tier-playbooks.md](references/tier-playbooks.md).

| Tier | When | What you deliver |
| --- | --- | --- |
| **A** | Image generation plus local image scripts (sharp, Pillow, ImageMagick, or equivalent) | Generate/cut out assets, normalize, assemble all 3 variations, exact-size export |
| **B** | Code and browser available, no image-gen | Real screenshots, user photos, official SVGs/logos composed in HTML/CSS/SVG and captured at exact target pixels |
| **C** | Chat only (no image or code tools) | Complete `COMPOSITION.md`, anti-repeat audit, and copy-paste prompts for every asset and all 3 variations |

If tools are ambiguous, ask once, then pick the highest tier you can actually run. Do not pretend Tier A when you cannot generate or edit images.

## Workflow (7 steps)

### Step 0: Scaffold and brand kit

1. Look for a project `brand-kit.md` (repo root, content folder, or beside sibling covers). If missing, offer to create one from [references/brand-kit-template.md](references/brand-kit-template.md) and wait for the human to fill or approve palette, type, and canvas sizes.
2. Detect available tools and lock Tier A, B, or C.
3. Scaffold a working folder (names can match the project; this layout is the default):

```text
thumbnail/
  raw/           # intermediates, cutouts, unused takes
  assets/        # normalized, text-free inputs ready to compose
  COMPOSITION.md # living brief (see Step 1)
```

Do not invent brand colors or fonts when a kit exists. Do not learn style blindly from prior generated covers when `brand-kit.md` is present (prevents style drift).

### Step 1: Prose brief and approval gate

Fill `COMPOSITION.md` from [references/composition-template.md](references/composition-template.md). Required sections:

- **Target and intent** (platform, exact pixel size, what the click should promise)
- **Hook + emphasized word/phrase** (short; respect brand max word count)
- **Anti-repeat check** against the last 3 to 5 recent or sibling covers (layout archetype, palette balance, pose, prop)
- **Asset list**: 1 to 3 non-face visual assets; optional restaged subject/face
- **Brand look** (from `brand-kit.md` when available)
- **Variations A / B / C**: genuinely distinct (different layout or metaphor, not minor color swaps)
- **`Pick:`** left empty for the human

**Stop here.** Present the brief and wait for human approval before generating or assembling anything. Edits to the brief happen before assets, not after a pile of failed finals.

### Step 2: Gather isolated assets

Collect or generate **isolated, text-free** assets only:

- Restaged subject/face (if used): keep identity faithful, restage on **2+ axes** (expression, pose, angle, prop). Prefer casual, authentic framing over a static headshot paste.
- Props and metaphors that support the hook
- Official logos / marks (SVG or clean PNG when possible)
- Real UI screenshots (Tier B especially)

Never bake headline text into raw assets. Text is composed later (Tier A assembly, Tier B HTML/CSS, or Tier C assembly prompts).

### Step 3: Clean and normalize assets

- Remove backgrounds (alpha cutout or chroma) so subjects sit cleanly on the canvas
- Normalize dimensions and margins so no asset dominates by accident
- Save cleaned files under `thumbnail/assets/`; keep messy intermediates in `thumbnail/raw/`

Skip only what the active tier cannot do (Tier C documents the cleaning steps for the human instead).

### Step 4: Assemble all 3 variations

Build **all three** approved variations (A, B, C) using the locked tier playbook in [references/tier-playbooks.md](references/tier-playbooks.md).

Each variation must stay faithful to the approved brief: same hook and brand look, different composition idea. Do not collapse to one favorite early.

### Step 5: Human pick and exact-size export

1. Present all 3 variations side by side (or clearly labeled) for the human to pick or blend.
2. Write the choice into `COMPOSITION.md` (`Pick: A`, `B`, `C`, or a short blend note).
3. Export the winner to the **exact** target pixels (examples: 1200x630 blog OG, 1280x720 YouTube). Use edge-sampled padding or a deliberate crop. **Zero distortion** (no non-uniform stretch).

### Step 6: Small-size readability gate and archive

1. Inspect the final image scaled to about **320px wide** (mobile/feed size).
2. Gate: the hook must be legible in about one second; the subject or key asset must still read; clutter must not mud the center.
3. If the hook fails or all variations feel weak, loop back (brief, assets, or assembly). Do not ship mud.
4. When finalized, archive or tidy intermediates (`raw.tar.gz` or keep `thumbnail/raw/` clearly disposable). Keep `COMPOSITION.md` and the exported final.

## Hard guardrails

- **Anti-repeat:** Check recent/sibling covers before locking variations. Vary layout archetype, palette balance, pose, and prop.
- **Brand kit wins:** Never copy style from old generated covers when `brand-kit.md` exists.
- **No text in raw assets:** Headlines and labels are composed in assembly, not burned into source images.
- **Restage humans:** If a person appears, change at least two of expression, pose, angle, prop. Do not reuse the same static headshot crop.
- **Never skip gates:** Human brief approval (Step 1) and ~320px readability (Step 6) are mandatory.

## Anti-patterns

| Do not | Do instead |
| --- | --- |
| One prompt for a finished cover | Brief → assets → 3 variations → pick → export → 320px check |
| Three near-identical color swaps | Three different layouts or metaphors |
| Pasting the same headshot every week | Restage on 2+ axes |
| Baking the title into the subject render | Keep assets text-free; set type in assembly |
| Stretching to hit 1200x630 | Pad with edge-sampled color or crop intentionally |
| Shipping because it looked fine at full size | Fail the 320px gate and regenerate |

## References

- [Brand kit template](references/brand-kit-template.md)
- [Composition brief template](references/composition-template.md)
- [Tier playbooks (A / B / C)](references/tier-playbooks.md)
