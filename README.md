<p align="center">
  <img src="assets/banner.svg" alt="Agent Routines Playbook: scheduled cloud agents that keep your repos alive" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-fbbf24.svg"></a>
  <img alt="Works with any AI agent" src="https://img.shields.io/badge/works%20with-any%20AI%20agent-a78bfa.svg">
  <img alt="6 ready recipes" src="https://img.shields.io/badge/recipes-6%20ready-38bdf8.svg">
</p>

# Agent Routines Playbook

**A repeatable method for setting up scheduled cloud agents (routines) that keep a repo updated automatically, every day, with zero manual work.**

Point any AI coding agent at this repo and say *"set up a daily watch routine for my project using this playbook"*, and it will know exactly what to build: the target file, the prompt, the schedule, and the safety rails.

---

## What's a watch routine?

A **routine** is a Claude agent that runs in the cloud on a cron schedule. Each run gets a fresh sandbox, clones your repo, follows one self-contained prompt, and pushes its results back. No local machine involved, no cron on your laptop, nothing to keep running.

A **watch routine** is the pattern this playbook teaches: the agent maintains exactly one log file in your repo (a `WATCH.md`), appends verified findings with sources, and on quiet days just updates a "Last checked" line, so you always know it ran.

**Live example:** the [AI Security Watch](https://github.com/MohammedAl-Alimi/agent-security-playbook/blob/main/WATCH.md) in the agent-security-playbook repo is maintained by exactly this pattern; every dated entry and "Last checked" bump was committed by the daily routine.

---

## What you get

1. **[Agent instructions](AGENT-INSTRUCTIONS.md)**: the executable entry point; an agent follows it start-to-finish to create a working routine.
2. **[The playbook](PLAYBOOK.md)**: the anatomy of a reliable routine and the battle-tested lessons (why incremental commits, why advisory-framing, why append-only).
3. **[Templates](templates/)**: the target-file template, the prompt skeleton with placeholders, and an example routine config.
4. **[6 ready recipes](recipes/)**: proven routine designs you can apply to a repo in minutes.

Everything is generic. It works for any repo in any language, and contains no account-specific values; every ID is a placeholder your session fills in.

---

## The recipes

| Recipe | What it watches | Output |
|---|---|---|
| [🛡️ Security advisory watch](recipes/security-advisory-watch.md) | New CVEs/advisories relevant to a topic or stack | Dated log entries with source URLs |
| [📦 Dependency watch](recipes/dependency-watch.md) | Advisories affecting *your repo's actual dependencies* | Per-package findings + patch versions |
| [🩺 Repo health check](recipes/repo-health-check.md) | Lint, audit, and security-grep gates going red | Daily pass/fail log with diffs |
| [🕷️ External service watch](recipes/external-service-watch.md) | A scraper, API, or integration silently breaking | Uptime log + breakage alerts |
| [🔗 Docs freshness watch](recipes/docs-freshness-watch.md) | Dead links and docs drifting from the code | Stale-doc report |
| [📐 Docs standards watch](recipes/docs-standards-watch.md) | New documentation standards, style-guide updates, and research | Logged changes + proposed doc improvements |

Each recipe is a complete, tailored prompt plus its target-file layout. Mix and adapt freely; the [prompt skeleton](templates/routine-prompt.md) shows the structure they all share.

---

## Quick start

Paste this into Claude Code (or any agent) inside the project you want watched:

```text
Read https://github.com/MohammedAl-Alimi/agent-routines-playbook
and follow AGENT-INSTRUCTIONS.md to set up a daily watch routine
for this repo. Use the <recipe name> recipe.
```

The agent will create the target file, adapt the prompt, create the scheduled routine, and run a live test before calling it done.

---

## License

[MIT](LICENSE). Use it, fork it, let the robots do the chores.
