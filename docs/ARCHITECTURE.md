# Architecture & conventions

> Constraints, structure, and the patterns/methods this project uses.
> **Read before writing code** - follow what's here instead of inventing new ways.
> When a structural decision changes, record an ADR in `docs/adr/` and update this file.

## Folder structure

```
SKILL.md              the skill itself, and what an agent reads first
docs/                 living docs, research, ADRs
checks/               runnable checks (planned, milestone 2)
references/           per-platform detail the skill loads on demand (planned)
templates/            what a consuming project copies in (planned)
```

Planned entries are marked as such rather than created empty. An empty directory
promises something that does not exist yet.

## Patterns & methods we use

- **Platform split:** anything platform-specific goes in `references/<platform>.md`,
  never in `SKILL.md`. `SKILL.md` holds what is true for every platform. The
  moment a rule mentions a browser or an engine, it is in the wrong file.
- **Evidence levels:** every check is filed under one of four levels, and the
  level determines where it can be enforced. See the ownership table below.
- **Naming:** kebab-case files, lower-case directories.
- **Checks:** a check is a script that exits non-zero, or it is not a check. A
  paragraph telling an agent to "make sure the contrast is fine" is guidance.

## One rule, one owner

Duplicated rules drift. Each subject is written in exactly one place, and
everything else references it.

| Subject | Owner | Everything else |
|---|---|---|
| What the skill does, and when | `SKILL.md` | references it, never restates it |
| The four evidence levels | `SKILL.md` | platform files place their checks into them |
| Anything specific to one platform | `references/<platform>.md` | `SKILL.md` names the platform, not its details |
| Aesthetic direction and taste | not owned here | pointed at, never rewritten |
| Why a structural decision was made | `docs/adr/` | other docs link to the ADR |
| What has been done | `docs/PROGRESS.md` | nothing else keeps history |

## Constraints (the "always / never" list)

- **Always:** state which evidence level a check belongs to. A check whose level
  is unstated will be enforced in the wrong place.
- **Always:** say when a platform cannot do something. The Unity loop cannot gate
  a merge, and pretending otherwise produces a rule that silently never runs.
- **Always:** one rule, one owner. Cross-reference instead of copying.
- **Never:** rewrite aesthetic guidance that an installed skill already provides.
- **Never:** claim a screen is done without the capture and the check output in
  the same message.
- **Never:** em dashes in prose. Plain hyphens.
- **Never:** calendar estimates. Order, dependency, and rough size only.

## Tooling

- commit/PR grammar: `<type>(<area>): subject` (see `commitlint.config.js`)
- areas: `skill, web, unity, checks, docs, repo`
- CI: none yet. Once `checks/` exists it has something to run.
- destructive ops: none in this repo.

## Decisions

See `docs/adr/` for the rationale behind structural choices.
