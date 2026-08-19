# Blueprint

> The plan and shape of the project. Keep this honest - if the plan changes, update it.

## What we're building

An Agent Skill that gives a coding agent eyes on the UI it builds. Three parts: a
committed home for design decisions, an evidence standard that says what "done"
means for a screen, and a render-capture-critique-fix loop. Two platforms: web,
and a game engine (Unity first).

For a solo maintainer working with an agent, where nobody is going to review the
screens.

## Discovery decision (go / cautious-go / no-go)

- decision: **go**
- rationale: the gap is real and checked. Four widely-used design skills were
  read; all handle taste, none carries decisions across sessions, defines
  evidence, or touches a non-web platform. The web loop was built and run before
  committing to it.
- findings: [`docs/research/01-research.md`](research/01-research.md)

**The discovery pipeline was skipped, deliberately.** Phases 0 through 6 exist for
an idea whose worth is unknown. This one came out of a scoped issue on another
repo (`projectflow#22`), the research was already done, and there is no
go/no-go question left to answer. Running the phases would have been ceremony.
Recorded here because a skipped phase and a forgotten phase must not look the
same.

What was skipped and what stands in for it: no Phase 0 kill criteria, no red
team, no charter, no PRD. The research document carries the findings and this
file carries the plan.

## How it's built

```
design decisions (committed)
        │
        ▼
build a screen ──▶ render ──▶ capture ──▶ check ──▶ look ──▶ fix
                                   │         │        │
                          automated rules    │   model judgement
                          cheap measurements │
                                             ▼
                                    what needs a person
```

The four evidence levels are the spine of the whole thing. Details and the probe
that produced them are in the research document.

## Stack

- the skill: markdown, no runtime
- web checks: Node, Playwright, axe-core
- game checks: Unity Editor via MCP, live session only
- CI: to be decided

`docs/STACK.md` carries the detail.

## Milestone roadmap

Ordered by dependency. No calendar estimates.

| Milestone | Goal |
|---|---|
| 1: The skill exists | `SKILL.md`, the four evidence levels, where decisions live |
| 2: Web loop runs | capture and check script, evidence into a PR |
| 3: Unity loop runs | live-session capture, the asymmetry handled honestly |
| 4: Polish and publish | README, install path, projectflow points at it |

## Open decisions

> Issue-local decisions live as `## Options` in their issue and are picked at propose
> time. Cross-cutting ones are decided here or in an ADR before dependent issues start.

- **Depend on a craft skill, or stand alone?** projectflow's answer for
  superpowers was "use it if installed, fall back if not". The same shape
  probably fits `impeccable` / `taste-skill` / `frontend-design`, and the
  audit-only Vercel rule set composes with any of them.
- **Where design decisions live.** A section of `ARCHITECTURE.md`, its own file,
  or a token file that is the source of truth and generates the rest.
- **The loop's stopping rule.** Round cap, convergence, or a checklist passing.
  projectflow's three-brake pattern is worth reusing rather than inventing one.
- **Whether the checks ship as a script in this repo or as instructions.** A
  script is the first executable thing here and needs somewhere to run.

## Non-goals

- Aesthetic direction. Other skills do it well; this one points at them.
- Game level design and 3D art production. A different discipline.
- A hosted service, a dashboard, or anything with a server.
