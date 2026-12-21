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
| [agentic-system-design](skills/agentic-system-design/SKILL.md) | `engineering`, `architecture`, `agents` | Design or review a hybrid system of deterministic services plus bounded AI agents, with section checkpoints. Requires system-design. |
| [domain-driven-design](skills/domain-driven-design/SKILL.md) | `engineering`, `architecture`, `design` | Turn a PRD into a rich domain model: ubiquitous language, aggregates, value objects, and anti-anemic structure. |
| [explain-flow](skills/explain-flow/SKILL.md) | `engineering`, `onboarding`, `architecture` | Trace how data moves through code as one `→` chain of real hops, from trigger to the field that changed. |
| [game-design-workflow](skills/game-design-workflow/SKILL.md) | `engineering`, `product`, `game-dev` | Diagnose any game project's real state, pick one verified next move, and gate progress on evidence plus human play. |
| [millionaire-mindset](skills/millionaire-mindset/SKILL.md) | `business`, `strategy` | Grill an idea hot-seat style until it is the strongest, most pitchable version of itself. |
| [over-9000](skills/over-9000/SKILL.md) | `engineering`, `prompts`, `performance` | Rewrite an ordinary goal into delusional 10x to 100x targets, pick one, then attack it with measured verification. |
| [prd-review](skills/prd-review/SKILL.md) | `product`, `engineering` | Write or review a PRD for readiness: goals, scope, acceptance criteria, rollout, and sign-off, with section checkpoints. |
| [proof-first-teaching](skills/proof-first-teaching/SKILL.md) | `media`, `teaching`, `content` | Create, diagnose, or plan teaching content around checkable proof and the reason behind each step, not the bare artifact. |
| [simplify-module](skills/simplify-module/SKILL.md) | `engineering`, `refactoring` | Make existing code smaller and clearer in small verified steps, with every observable behavior kept. |
| [system-design](skills/system-design/SKILL.md) | `engineering`, `architecture` | Design or review classical distributed-system architecture with section checkpoints; continue with agentic-system-design when LLM agents are in scope. |
| [token-diet](skills/token-diet/SKILL.md) | `engineering`, `context`, `prompts` | Route work across 3 model levels (80% / 15% / 5%) picked from CursorBench, and watch token spend against the budget. |

Recommended chain for product and architecture work: `prd-review`, then `domain-driven-design`, then `system-design`, then `agentic-system-design` (only if agents are in scope). Each is recommended input to the next. Agentic requires system-design.

`domain-driven-design` produces a domain brief (glossary, bounded contexts + context map, aggregates with invariants, commands and events) for the consumers above. As a design phase, stop after workflow step 3 (Design the Domain Model) in section 4. Run step 4 at implementation.

## License

[MIT](LICENSE)
