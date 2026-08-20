# Routine Config Reference

What a routine's configuration consists of, with placeholder values. **Account-specific IDs (environment, routine/trigger, connectors) come from the creating user's account at creation time — never copy them from documents, examples, or other people's configs, and never commit them to a repo.**

## The pieces

| Field | What it is | Example / note |
|---|---|---|
| `name` | Display name in the routines dashboard | `"Dependency Watch — daily"` |
| `cron_expression` | 5-field cron, **UTC**, min interval 1 hour | `0 5 * * *` = daily 05:00 UTC |
| `run_once_at` | Alternative to cron: RFC3339 UTC timestamp, fires once | `2026-09-01T07:00:00Z` |
| `environment_id` | Which cloud environment runs it | from the user's account |
| `model` | Model for the run | a mid-tier model (e.g. Sonnet) is plenty for watch work |
| `sources` | Git repo(s) cloned into the sandbox | `https://github.com/OWNER/REPO` |
| `allowed_tools` | Tool allowlist for the run | see below |
| prompt (event message) | The self-contained instructions | from [`routine-prompt.md`](routine-prompt.md) |

## Recommended tool allowlist

Watch routines need exactly this much and no more:

```
Bash, Read, Write, Edit, Glob, Grep, WebSearch, WebFetch
```

Drop `WebSearch`/`WebFetch` for recipes that only run local commands (e.g. [repo-health-check](../recipes/repo-health-check.md)).

## Creating it

- **Claude Code session**: the `/schedule` skill walks through creation and loads the RemoteTrigger tool; give it the prompt, repo, cron, and model.
- **Web UI**: https://claude.ai/code/routines
- **Prerequisite either way**: the Claude GitHub App must have access to the target repo (https://github.com/apps/claude → Configure), or creation fails with an authentication error.

## Operating it

- Dashboard (pause, edit, run now, view runs): https://claude.ai/code/routines
- A failed or interrupted run is not a crisis: with the incremental-commit prompt structure, whatever was verified is already pushed, and the next scheduled run continues cleanly.
- To retire a routine, disable or delete it in the dashboard; the target file stays in the repo as a historical log.
