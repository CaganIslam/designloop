# designloop

> A design system, an evidence standard, and a render-look-fix loop.

An [Agent Skill](https://agentskills.io) that gives a coding agent eyes on the UI
it builds. For web, and for game engines.

**Status: early.** The research is done and lives in
[`docs/research/01-research.md`](docs/research/01-research.md). The skill itself
is being built issue by issue.

## The problem

An agent with a test suite can tell you whether the code works. An agent building
a screen has no equivalent, so "done" on a screen is an assertion rather than a
finding. Design guidance skills tell an agent what good looks like; none of them
say how it knows whether it got there.

## What it is meant to do

- **Hold the design decisions.** Tokens, type scale, spacing, component
  conventions, and for a game the readability rules, committed in the repo so
  they are decided once instead of re-decided per screen.
- **Define what counts as evidence.** Measured across four levels, not two:
  automated rules that pass or fail, cheap project-specific measurements no
  off-the-shelf tool runs, judgement from a capture, and the short list that
  genuinely needs a person.
- **Run the loop.** Render, capture, look, critique, fix, repeat, with a rule
  for when to stop.

## What it is not

Not a style opinion. [`frontend-design`](https://github.com/anthropics/skills),
[`impeccable`](https://github.com/pbakaus/impeccable), and
[`taste-skill`](https://github.com/Leonxlnx/taste-skill) already do that well.
designloop points at whichever is installed and brings the part they leave out.

## Method

This repo follows [projectflow](https://github.com/CaganIslam/projectflow):
issue-driven, one at a time, behind an approval gate, with living docs. The
discovery pipeline was deliberately skipped, and the reason is recorded in
[`docs/BLUEPRINT.md`](docs/BLUEPRINT.md).

## License

MIT (c) CaganIslam
