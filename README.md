# xisra-stack

Reusable [Agent Skills](https://agentskills.io) by [Israel Kouperman](https://xisra.com). Each skill is a folder under `skills/` with a `SKILL.md`, so it works with any agent the [skills CLI](https://skills.sh) supports.

## Install

```bash
npx skills add xIsra/xisra-stack                        # pick skills interactively
npx skills add xIsra/xisra-stack --skill explain-flow   # one skill
npx skills add xIsra/xisra-stack --list                 # list without installing
```

## Skills

Skills stay in flat folders at `skills/<name>/SKILL.md`. Optional discovery metadata uses `metadata.tags`: a quoted comma-separated lowercase string (Agent Skills `metadata` is a string-to-string map).

| Skill | Tags | Use it to |
| --- | --- | --- |
| [explain-flow](skills/explain-flow/SKILL.md) | `engineering`, `onboarding`, `architecture` | Trace how data moves through code as one `→` chain of real hops, from trigger to the field that changed. |
| [game-design-workflow](skills/game-design-workflow/SKILL.md) | `engineering`, `product`, `game-dev` | Diagnose any game project's real state, pick one verified next move, and gate progress on evidence plus human play. |
| [millionaire-mindset](skills/millionaire-mindset/SKILL.md) | `business`, `strategy` | Grill an idea hot-seat style until it is the strongest, most pitchable version of itself. |
| [over-9000](skills/over-9000/SKILL.md) | `engineering`, `prompts`, `performance` | Rewrite an ordinary goal into delusional 10x to 100x targets, pick one, then attack it with measured verification. |
| [proof-first-teaching](skills/proof-first-teaching/SKILL.md) | `media`, `teaching`, `content` | Create, diagnose, or plan teaching content around checkable proof and the reason behind each step, not the bare artifact. |
| [simplify-module](skills/simplify-module/SKILL.md) | `engineering`, `refactoring` | Make existing code smaller and clearer in small verified steps, with every observable behavior kept. |
| [thumbnail-composer](skills/thumbnail-composer/SKILL.md) | `media`, `design`, `thumbnails` | Compose blog, YouTube, or social thumbnails in reviewable steps (brief, assets, 3 variations, exact export), never as a one-shot image. |
| [token-diet](skills/token-diet/SKILL.md) | `engineering`, `context`, `prompts` | Route work across 3 model levels (80% / 15% / 5%) picked from CursorBench, and watch token spend against the budget. |

## License

[MIT](LICENSE)
