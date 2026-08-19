# Stack & providers

> The internal stack plus every external provider/dependency - role, tier, env var(s),
> data sent, data residency, cost, and link.
> Doubles as the privacy / data-flow map: **check this before sending confidential data
> to any provider.**

## Stack

- **the skill itself**: markdown. No runtime, no build step.
- **web checks**: Node 20+, [Playwright](https://playwright.dev) (headless
  chromium), [axe-core](https://github.com/dequelabs/axe-core). Both are npm
  dev dependencies of the project being checked, not of this repo.
- **game checks**: Unity Editor plus an MCP server that can capture the Game or
  Scene view. Verified present in one project as
  `com.coplaydev.unity-mcp`. Requires a live Editor; `-batchmode -nographics`
  has no graphics device and cannot produce a frame.
- **datastore**: none.
- **hosting**: none.

## External providers

| Provider | Role | Tier/plan | Env var(s) | Data sent | Residency | Cost | Link |
|---|---|---|---|---|---|---|---|
| GitHub | code hosting, issues, PRs | free public repo | none | repository contents, issue and PR text | US | $0 | https://github.com |

Nothing else. The checks run locally against the maintainer's own project.

## Data that may leave the box

- Repository contents and issue text to GitHub, which is what a public repo means.
- **Screenshots do not leave the box by default.** Captures are written to disk
  and read locally. If a screen shot ends up attached to a PR or an issue it is
  published, so a capture of a screen containing real user data must not be
  attached. This is worth stating because the whole point of the skill is to
  produce images of the product.
- Nothing else. No analytics, no telemetry, no model provider called by this
  repo's own code.
