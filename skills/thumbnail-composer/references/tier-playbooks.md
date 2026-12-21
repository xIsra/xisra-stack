# Tier playbooks

Concrete execution for [thumbnail-composer](../SKILL.md). Lock one tier in Step 0. Follow the matching playbook in Steps 2 to 5. Templates: [brand-kit-template.md](brand-kit-template.md), [composition-template.md](composition-template.md).

Tool names below are examples. Use whatever equivalent you have locally. Do not assume a paid API or a single vendor.

---

## Tier A: Image-gen + local image scripts

**Needs:** an image generator you can call, plus local cutout/resize tooling (sharp, Pillow, ImageMagick, rembg, or similar).

### Assets (Steps 2 to 3)

1. For each row in the approved asset list, generate or collect an **isolated, text-free** image (subject, prop, logo, UI crop).
2. Subject prompts (when used): identity-faithful; specify expression, pose, angle, and prop explicitly so restaging is real, not a crop of last week's face.
3. Remove backgrounds to alpha (or chroma key when alpha tools are missing).
4. Normalize: consistent max edge, modest padding, similar visual weight across assets.
5. Save cleaned files to `thumbnail/assets/`; keep rejects in `thumbnail/raw/`.

### Assembly (Step 4)

1. Build three separate compositions matching variations A, B, and C.
2. Prefer a deterministic compositor when available (HTML/CSS/SVG screenshot, canvas script, or layered image script) so type stays sharp. If you must use image-gen for assembly, pass cleaned assets as references and still keep type editable when the stack allows it.
3. Place brand type per the brief: hook, emphasis, safe margins. Do not regenerate burned-in title text inside subject assets.
4. Export working masters larger than or equal to the target size; keep layers or source files when possible.

### Export (Step 5)

1. After human pick, resize/crop to **exact** target pixels.
2. Padding: sample edge colors or use the brand background. Crop: intentional, not accidental.
3. Never non-uniformly scale (no stretch to force aspect ratio).

### Sharp / Pillow / ImageMagick hints

Use any one stack; adapt commands to your environment.

- **Cutout:** rembg, a remove-bg CLI, or manual mask; write PNG with alpha.
- **Normalize:** fit inside a box with padding (`sharp.resize`, Pillow `thumbnail`, `magick ... -resize`).
- **Exact export:** resize covering the target, then crop center (or brief-specified focal point), or letterbox on brand background to exact `WIDTHxHEIGHT`.

---

## Tier B: Code / browser, no image-gen

**Needs:** ability to write HTML/CSS/SVG (or similar) and capture a screenshot at exact pixels (headless browser, Playwright, Puppeteer, or design tool export).

### Assets (Steps 2 to 3)

1. Prefer **real** inputs: product screenshots, user-supplied photos, official SVG/PNG logos.
2. Cut out photos when needed (same alpha tools as Tier A if available; otherwise shoot/capture on a clean background).
3. Normalize screenshots: consistent window chrome policy (show or hide), crop to the meaningful UI, export PNG.
4. Never invent a fake UI when a real one can be captured.

### Assembly (Step 4)

1. Create three static pages or frames (A, B, C), each exactly the target aspect ratio (or larger with a known scale factor).
2. Compose with HTML/CSS/SVG: brand background, positioned assets, real font files or system fonts named in the brand kit.
3. Set the hook as real text nodes (not images of text) so it stays crisp.
4. Keep variations structurally different: e.g. left-type / right-subject vs full-bleed subject with corner type vs centered stacked type with prop cluster.

### Capture and export (Step 5)

1. Screenshot each variation at the **exact** target width and height (device scale 1, no scrollbars, no OS chrome).
2. After human pick, keep that capture as the final (or re-capture the winner once more cleanly).
3. If the frame was larger, downscale uniformly, then crop or pad to exact pixels without distortion.

### Minimal page sketch

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <style>
      html, body { margin: 0; }
      .canvas {
        width: 1200px;
        height: 630px;
        position: relative;
        overflow: hidden;
        background: /* brand background */;
        color: /* brand ink */;
        font-family: /* brand display */;
      }
      .hook { /* size for 320px readability */ }
      .emphasis { color: /* brand accent */; }
      .asset { position: absolute; /* per variation */ }
    </style>
  </head>
  <body>
    <div class="canvas">
      <h1 class="hook">Hook with <span class="emphasis">emphasis</span></h1>
      <img class="asset" src="assets/example.png" alt="" />
    </div>
  </body>
</html>
```

Capture the `.canvas` box at 1200x630 (or your target), not the full browser window.

---

## Tier C: Chat only (prompt pack)

**Needs:** none beyond chat. You output everything the human (or another harness) needs to run elsewhere.

### Deliverables

1. Completed `COMPOSITION.md` (all sections except `Pick:` and the final 320px results).
2. Anti-repeat audit filled against the covers the human listed or described.
3. A **prompt pack** with copy-paste blocks:

#### Isolated asset prompts

One prompt per asset ID. Each prompt must:

- Request a single subject on a plain or easily removable background
- Forbid readable headline text, watermarks, and logos unless the asset *is* the logo
- Encode restage axes for subjects (expression, pose, angle, prop)
- Note desired aspect or framing for later cutout

#### Cleaning instructions

Short human steps: remove background, trim margins, export PNG with transparency, save under `assets/`.

#### Assembly prompts (A, B, C)

One prompt per variation. Each prompt must:

- State exact canvas size
- Reference the cleaned asset roles (not "make a nice thumbnail")
- Include the exact hook string and which word to emphasize
- Describe layout archetype and negative space
- Restate brand palette and fonts by name/hex from the kit
- Forbid changing the wording

#### Export and gate checklist

Remind the human to:

1. Pick one variation (or blend) and write `Pick:`
2. Export exact pixels with pad/crop, no stretch
3. View at ~320px wide and loop if the hook fails

### Prompt pack shape

```text
## Asset A1
[paste-ready prompt]

## Asset A2
[paste-ready prompt]

## Subject S1 (optional)
[paste-ready prompt + 2 restage axes]

## Clean
1. ...
2. ...

## Assemble A (1200x630)
[paste-ready prompt]

## Assemble B (1200x630)
[paste-ready prompt]

## Assemble C (1200x630)
[paste-ready prompt]

## After pick
- Export exact size, no distortion
- 320px readability gate
- Archive raw takes
```

Tier C stops after delivering the pack and brief. Do not claim images were generated when they were not.
