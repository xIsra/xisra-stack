# xisra-stack

Reusable [Agent Skills](https://agentskills.io) by [Israel Kouperman](https://xisra.com). Skills live at `skills/<field>/<skill-name>/SKILL.md`, so they work with any agent the [skills CLI](https://skills.sh) supports. The CLI (v1.11.0+) discovers nested skills recursively up to depth 3.

## Install

```bash
npx skills add xIsra/xisra-stack                        # pick skills interactively
npx skills add xIsra/xisra-stack --skill explain-flow   # one skill
npx skills add xIsra/xisra-stack --list                 # list without installing
```

## Skills

Fields: `engineering`, `product`, `business`, `marketing`, `media`. Put each new skill under `skills/<field>/<name>/` with a `SKILL.md`, and set `metadata.field` in the frontmatter to match the folder.

### Engineering

| Skill | Use it to |
| --- | --- |
| [explain-flow](skills/engineering/explain-flow/SKILL.md) | Trace how data moves through code as one `→` chain of real hops, from trigger to the field that changed. |
| [simplify-module](skills/engineering/simplify-module/SKILL.md) | Make existing code smaller and clearer in small verified steps, with every observable behavior kept. |
| [token-diet](skills/engineering/token-diet/SKILL.md) | Route work across 3 model levels (80% / 15% / 5%) picked from CursorBench, and watch token spend against the budget. |

### Business

| Skill | Use it to |
| --- | --- |
| [millionaire-mindset](skills/business/millionaire-mindset/SKILL.md) | Grill an idea hot-seat style until it is the strongest, most pitchable version of itself. |

### Media

| Skill | Use it to |
| --- | --- |
| [proof-first-teaching](skills/media/proof-first-teaching/SKILL.md) | Create, diagnose, or plan teaching content around checkable proof and the reason behind each step, not the bare artifact. |

## License

[MIT](LICENSE)
