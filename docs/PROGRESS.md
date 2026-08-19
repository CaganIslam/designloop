# Progress log

> The project's memory - what's been done. Newest first.
> **Append an entry after every issue / PR / milestone.** One short bullet block each.

<!-- Template for an entry:

## YYYY-MM-DD - <short title>
- Issue: #N  ·  PR: #M  ·  Milestone: <name>
- What changed: <one or two plain lines>
- Notes for next time: <anything that will save future-you time>
-->

## 2026-08-19 - Repo bootstrapped, research landed

- Milestone: Milestone 1: The skill exists
- What changed: repo created and bootstrapped with projectflow (labels,
  milestones, issue forms, PR template, main ruleset, living docs). Areas set to
  skill / web / unity / checks / docs / repo. The research that justified the
  project moved in as `docs/research/01-research.md`, and `BLUEPRINT.md` records
  why the discovery pipeline was skipped.
- Notes for next time: the bootstrap copies templates that still contain em
  dashes; they were stripped by hand here. Worth fixing upstream in projectflow
  rather than repeating per project. The Projects v2 board was skipped because
  the gh token lacks the `project` scope: `gh auth refresh -s project,read:project`.
