# Research: a design story for projectflow (issue #22)

Two desk lanes and two hands-on probes. Where a finding came from a probe it says
so, and where it came from someone else's writing it says that too. Provenance
matters here for the same reason it now matters in the pipeline.

---

## 1. The evidence split is three-way, not two-way

The plan assumed two categories: what an agent can check automatically, and what
needs human eyes. The probe says there are four, and the two in the middle are
where most of the value is.

**Probe.** A deliberately flawed page (low-contrast subtitle, 22x22 button,
unlabelled input, missing alt) rendered with Playwright at 390 and 1280, then run
through axe-core, then looked at.

**a) Automated pass/fail.** axe-core returned, at both widths:

```
color-contrast   serious   1 node
image-alt        critical  1 node
landmark-one-main moderate 1 node
region           moderate  4 nodes
```

Real findings, real severities, no judgement involved. This is the part that can
sit in CI and block a merge.

The ceiling on it is known and low. Deque's study across 2,000+ audits and 13,000
pages puts automated detection at about **57% of issues by volume**; other
write-ups put Lighthouse at 30-50%. Whatever the exact number, the majority of
what matters is not caught by a rule engine.

**b) Cheap custom measurement.** axe did **not** flag the 22x22 button or the
21px-tall input. Six lines of `getBoundingClientRect` did:

```
BUTTON w=22 h=22
INPUT  w=153 h=21
```

This is a whole category the off-the-shelf tools skip and nobody sets up, because
each measurement is trivial and there are dozens of them: tap target size, line
length, text overflow at the narrowest width, contrast of a specific token pair,
whether every interactive element has a focus style. Cheap, deterministic, and
project-specific.

**c) Model judgement from a screenshot.** Looking at the 390px capture surfaced
three things neither of the above produced: the two cards stay side by side and
go cramped instead of stacking, the small button under "3 orders" reads as an
orphan with no relationship to anything, and the header-to-content rhythm is
uneven. None of these is a rule violation. All of them are visible.

This category did not exist in the original plan and it is the one that changes
the design of the skill. An agent that can see its own output is not choosing
between "automated check" and "ask the human" - it has a middle gear.

**d) Human only.** Taste, brand fit, whether the thing feels right, motion
timing. Unchanged.

---

## 2. The web loop works out of the box, and the cost is small

**Probe.** From nothing to screenshots plus an axe report: one `npm i axe-core
playwright`, one 20-line script, chromium already cached locally. Both viewport
captures written to disk and readable as images.

Nothing exotic is needed. This matters because projectflow has to work in a fresh
repo, and a verification story that needs a service or a subscription would not
survive contact with a real project.

The wider write-ups agree on the shape. The agentic coding handbook and several
2026 skill round-ups converge on the same loop - headless browser, screenshot per
breakpoint, critique against the screenshot, fix, repeat - and describe it as the
highest-leverage single addition for design work. What they mostly describe is a
human driving it; the version worth building is the one where the loop closes
without a human in the middle for the first few rounds.

---

## 3. Unity is structurally different, and this is the finding that shapes everything

**Probe.** `Corporate Runner` runs Unity 6000.4.3f1 and already has
`com.coplaydev.unity-mcp` in its package manifest. So the capability is one step
away rather than hypothetical.

Two constraints found:

- **The MCP server is not registered in this session.** Only `moodle` is
  connected. The package being in the project is not the same as the tools being
  reachable, and wiring it up needs the maintainer.
- **`-batchmode -nographics` has no graphics device, so it cannot produce a
  frame.** This is documented behaviour, not a bug to work around. Unity visual
  verification needs a live Editor or a real windowed player.

The consequence is an asymmetry that has to be designed for rather than papered
over:

| | Web | Unity |
|---|---|---|
| Where the loop runs | headless, anywhere | live Editor session |
| Can it gate a PR | yes | no |
| Evidence in a PR | screenshot committed by CI | screenshot captured during the session |

So the game half of this skill cannot be a merge gate. It is an interactive-loop
practice: capture, look, fix, and attach what was captured. Pretending otherwise
would produce a rule that quietly never runs, which is exactly the failure
projectflow just spent a milestone fixing.

Where Unity MCP servers do exist, screenshot support is the norm rather than the
exception. The installed `unity-mcp-skill` documents
`manage_camera(action="screenshot", include_image=True)` returning a base64 PNG
straight to the model, plus scene-view capture and a batch surround mode. Other
implementations advertise the same. The capability is not in doubt; the runtime
requirement is.

---

## 4. Shared tokens between web and Unity: possible, and not worth it here

The theory is attractive. Unity's UI Toolkit styles with USS, whose syntax is
CSS's with Unity-specific overrides, and Style Dictionary emits arbitrary target
formats from one token source. One token file feeding both sides is plausible.

**Probe kills it for this project.** `Corporate Runner` has **0** `.uxml`/`.uss`
files and **7** scenes containing uGUI canvases. It is a uGUI project. Sharing
tokens would mean migrating the UI layer to UI Toolkit first, which is a large
piece of work justified by nothing here.

No off-the-shelf Style Dictionary USS format was found either, so even on a UI
Toolkit project this would be custom work.

Recorded as investigated and rejected, with the condition that would reopen it: a
new Unity project built on UI Toolkit from the start.

---

## 5. The craft half is already well served, and should not be rewritten

Verified through the GitHub API rather than taken from the article that listed
them, because the article's numbers were stale by roughly half:

| Skill | Repo | Stars | What it is |
|---|---|---|---|
| `frontend-design` | `anthropics/skills` | 170k (repo) | aesthetic direction, installed here already |
| `impeccable` | `pbakaus/impeccable` | 60.5k | reference files per topic, brand vs product modes, browser loop |
| `taste-skill` | `Leonxlnx/taste-skill` | 78.0k | anti-generic dials, variants |
| Vercel guidelines | `vercel-labs/agent-skills` | 30.2k | audit-only quality gate, ~100 rules |

Two distinct jobs are visible in that list, and they do not conflict: **generation
with a point of view** (the first three) and **audit against a rule set** (the
last). The installed `frontend-design` skill is strong on the first - it names the
three looks AI defaults to and tells the agent to spend its freedom elsewhere,
which is the sharpest thing in any of them.

What none of them does:

- carry design decisions across sessions as a committed artifact
- say what counts as evidence that a screen is done
- handle anything that is not a web page

That is the gap, and it is the projectflow-shaped part of the problem.

For games specifically, the art-direction writing found is prose advice - pick a
style you can execute, keep the UI consistent with it, prioritise readability -
with no mechanism attached. So the game side of this skill is a **written style
guide plus the live capture loop**, not a rule engine, and it should say that
plainly rather than inventing checks that do not exist.

---

## 6. What this suggests the skill actually is

Not a style opinion. That exists, is good, and is one line of configuration away.

The content that is missing:

1. **A home for design decisions** so they are made once rather than re-decided
   per issue. Tokens, type scale, spacing, component conventions, and for a game
   the readability rules and the UI style guide.
2. **The three-way evidence split**, written per platform, so "done" on a screen
   means something. Automated rules, cheap custom measurements, model judgement
   from a capture, and an explicit short list of what genuinely needs a person.
3. **The loop**: render, capture, look, critique, fix, repeat, with a stopping
   rule so it does not polish forever.
4. **The Unity asymmetry**, stated rather than hidden: no merge gate, evidence
   captured in-session.
5. **A pointer to whichever craft skill is installed**, and its own thin fallback
   if none is.

---

## Open decisions

- **Depend on `impeccable` or `taste-skill`, or stay standalone?** projectflow's
  existing answer for superpowers was "use it if installed, fall back if not".
  The same shape fits, and the audit-only Vercel set composes with either.
- **Unity MCP wiring.** The package is in the project; the server is not
  connected. Needs the maintainer, and needs Unity open.
- **Where design decisions live.** A section of `ARCHITECTURE.md`, its own file,
  or a token file that is the source of truth and generates the rest.
- **Whether the loop's stopping rule is round-count, convergence, or a checklist
  passing.** The pipeline already has a three-brake pattern worth reusing.

## Sources

- https://tweag.github.io/agentic-coding-handbook/WORKFLOW_VISUAL_FEEDBACK/
- https://ruoqijin.com/blog/frontend-design-skills-ai-agents
- https://www.a11yflow.dev/blog/how-accessibility-scores-are-calculated
- https://inclly.com/resources/axe-vs-lighthouse
- https://docs.unity3d.com/6000.3/Documentation/Manual/desktop-headless-mode.html
- https://github.com/CoplayDev/unity-mcp
- https://github.com/IvanMurzak/Unity-MCP
- https://styledictionary.com/
- https://docs.unity3d.com/6000.2/Documentation/Manual/UIE-USS.html
- https://github.com/sinanata/unity-ui-toolkit-design-system
- https://www.wayline.io/blog/cult-of-good-enough-indie-game-art
