# SignalCheck

**Beyond stars: real-world adoption, maintenance health and Claude Skill quality for any GitHub repo.**

**Live app: https://fpizzuta.github.io/signalcheck/**

Try it on a repo: [anthropics/skills](https://fpizzuta.github.io/signalcheck/?repo=anthropics/skills) or [fastapi/fastapi](https://fpizzuta.github.io/signalcheck/?repo=fastapi/fastapi)

Star counts tell you what is popular, not what is healthy. SignalCheck reads a repository's public signals and gives it two scores, plus a line-by-line explanation of every point.

## What it scores

| Score | What it measures |
|---|---|
| **Substance** (0-100) | Four pillars of 25 points each |
| **Hype Index** (0-100) | Popularity only: star magnitude (log scale, max 60) plus lifetime star velocity (max 40). It does not feed into Substance. |

The four Substance pillars:

1. **Adoption and Ecosystem**: fork-to-star ratio, public dependents (via deps.dev), forks as a usage stand-in for skill repos.
2. **Maintenance and Survival**: recent pushes, tagged releases, issue turnaround, archived or stale status.
3. **Contributors, Tests and CI**: contributor breadth (bots excluded), tests or evals, CI (GitHub Actions, CircleCI, GitLab CI, Azure Pipelines, Jenkins, Travis CI, Bitrise).
4. **Claude Skill and Prompt Audit** (skill repos) or standard hygiene (other repos): SKILL.md structure, frontmatter validity, description quality, context cost, and a heuristic scan of bundled scripts.

## Why a repo got its score

The "How this score was calculated" section lists every scoring line with points earned out of the maximum, the value that was measured, and the threshold used. The verdict explains which rule matched. The copied Markdown report includes the same tables. The rubric is a fixed set of heuristics applied the same way to every repo. It is not a judgment of quality or a security audit.

## Skill repos

A repo is treated as a skill repo when it contains SKILL.md files in visible folders. For each sampled SKILL.md, SignalCheck checks:

- frontmatter parses, and `name` is lowercase kebab-case, 64 characters or fewer, and matches the folder
- `description` is present and 1,024 characters or fewer
- `allowed-tools` declaration
- estimated context cost: always-loaded tokens (name plus description) versus on-trigger body tokens

"Tokens" here are an estimate (characters divided by 4). SignalCheck never calls Claude or any AI API, so it uses none of your Claude usage.

## Using it

- Open the live app, paste `owner/repo` or a GitHub URL, and press Audit.
- Deep link to a repo with `?repo=owner/repo`.
- Anonymous GitHub API access allows 60 requests per hour. If you hit the limit, click **Add GitHub Token** and paste a personal access token (no scopes needed for public repos). The token lives in `sessionStorage` for the current tab only and is sent only to api.github.com.

## How it works

SignalCheck is a single static file, `index.html` (HTML, Tailwind CDN, vanilla JavaScript). Everything runs in your browser. It calls the GitHub REST API and the deps.dev API directly. There is no server and no build step.

To run it locally, open `index.html` in a browser. To host your own copy, enable GitHub Pages on the `main` branch, root folder.

## Limitations

- Heuristics, not verdicts. A low score means the visible signals are weak, not that a repo is bad.
- CI that runs on an external service is not visible to the check.
- Mixed-license repos can show "No License" because of how GitHub detects licenses.
- The script scan looks for a few red-flag patterns in up to 3 sampled scripts. It is not a security audit.
- Large repos can have truncated file trees, which the report flags.
