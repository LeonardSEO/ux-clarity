# UX Clarity

[![Validate skill](https://github.com/LeonardSEO/ux-clarity/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/LeonardSEO/ux-clarity/actions/workflows/validate.yml)
[![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-12675b.svg)](LICENSE)
[![Agent skill](https://img.shields.io/badge/agent_skill-SKILL.md-253754.svg)](SKILL.md)

**Help coding agents spot where users get stuck and make the smallest change that helps.** UX Clarity reviews navigation, labels and task flows in websites and apps. It works with Codex, Claude Code and other agents that support `SKILL.md`.

[Install](#install) · [Try it](#try-it) · [Worked examples](references/worked-example.md) · [Evaluation results](evals/results.md)

**Which resource will exceed its plan limit?**

![Before, three tabs separate current usage, forecasts and limits. After, a single table shows storage rising from 84 GB to 112 GB against a 100 GB limit, while seats stay within plan.](assets/comparison.svg)

In this example, a billing admin has to remember values across three tabs. Putting each forecast beside its limit makes the **12 GB storage shortfall** visible in one row. On a phone, keep those same values together under each resource.

## Install

Run this in your project and select your coding agent.

```bash
npx skills add LeonardSEO/ux-clarity
```

The [Skills CLI](https://github.com/vercel-labs/skills) installs locally by default. The skill itself is Markdown and has no runtime dependencies. Choose one installation method per agent.

<details>
<summary>Install for Codex and Claude Code, or install globally</summary>

Install for both agents in the current project.

```bash
npx skills add LeonardSEO/ux-clarity --skill ux-clarity --agent codex claude-code -y
```

Install across projects.

```bash
npx skills add LeonardSEO/ux-clarity -g
```

</details>

<details>
<summary>Install from the Claude Code marketplace</summary>

Run these commands inside Claude Code.

```text
/plugin marketplace add LeonardSEO/ux-clarity
/plugin install ux-clarity@leonardseo
```

For a local checkout, replace `LeonardSEO/ux-clarity` with its absolute path.

</details>

<details>
<summary>Install manually without Node.js</summary>

Copy `SKILL.md`, `references/` and `agents/` together into the appropriate directory.

| Agent | Current project | All projects |
| --- | --- | --- |
| Codex | `.agents/skills/ux-clarity/` | `~/.agents/skills/ux-clarity/` |
| Claude Code | `.claude/skills/ux-clarity/` | `~/.claude/skills/ux-clarity/` |

</details>

## Try it

In Codex, start with the prompt below. In Claude Code, use `/ux-clarity` for a standalone install or select UX Clarity from the plugin menu.

```text
$ux-clarity Review our billing dashboard. Can an admin tell which
resources will exceed their limits next month? Show the evidence,
recommend the smallest fix and explain how to test it. Do not edit code.
```

| Mode | Example request | What you get |
| --- | --- | --- |
| **Audit** | Why do people lose their place after opening an album? | Prioritized findings, evidence and checks. No edits. |
| **Structure** | Should issue statuses be tabs or filters if people combine them with an owner? | A recommended layout and the trade-offs behind it. |
| **Implement** | Move digest settings above Leave workspace and verify keyboard order. | Scoped edits, checks performed and remaining uncertainties. |

A narrow question gets a short answer. A broader review follows the task across screens, roles and recovery paths. If the evidence supports the current design, the agent can recommend keeping it.

## What a finding looks like

> **Music library · Returning from album details · Severity 2 of 4**
>
> **Verified in the example recording** — Back clears the Downloads filter and returns to the top of the list. The listener has to filter and scroll again.
>
> **Suggested change** — Restore the filter and visible album. If the download has disappeared, keep the filter and focus a remaining album or show the empty state.
>
> **How to check** — Open a downloaded album halfway down the list, go back and check the filter, position and focus. Repeat after removing the download.

This fictional [worked example](references/worked-example.md) illustrates how findings separate **verified** behavior, **reported** symptoms and **inferred** causes. Severity reflects the impact of an individual issue. A screenshot can suggest a problem, but it cannot establish how Back behaves.

## Explore the skill

| If you need to… | Read |
| --- | --- |
| Understand the workflow and boundaries | [Skill instructions](SKILL.md) |
| Choose between tabs, filters and separate pages | [Pattern selection](references/pattern-selection.md) |
| Find decisions that depend on memory | [Cognitive load](references/cognitive-load.md) |
| Organize operational screens | [Dashboards, tables and forms](references/dashboards-tables-forms.md) |
| Prioritize findings by impact | [Heuristic audit](references/heuristic-audit.md) |
| Check keyboard access, focus and recovery | [Interaction patterns](references/interaction-patterns.md) · [Validation](references/validation.md) |

## Validation and contributions

The [GitHub Actions workflow](.github/workflows/validate.yml) checks metadata, local Markdown file links and Markdown formatting on pushes and pull requests.

The [behavioral evaluation](evals/README.md) compares agents with and without the skill on ten synthetic tasks. In the [initial comparison](evals/results.md), both groups made several of the same layout decisions. The clearest difference was how explicitly agents described their evidence. These exercises do not measure usability with real users.

To contribute, [open an issue](https://github.com/LeonardSEO/ux-clarity/issues) or submit a pull request. Include the user’s task, what happened, what you expected and a way to check the outcome.

## Credits and license

UX Clarity draws on [Design with Intent](https://github.com/ghaida/intent), [Uxcel Lab](https://github.com/Uxcel-Lab/product-skills), [Wondel.ai](https://github.com/wondelai/skills) and [Impeccable](https://github.com/pbakaus/impeccable). The [source notes](references/source-notes.md) document the individual contributions, adaptations and upstream licenses.

Released under the [MITNC-1.0 License](LICENSE).
