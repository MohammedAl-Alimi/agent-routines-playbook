# Agent Instructions

You are an AI coding agent. A user has pointed you at this repo and asked you to set up a scheduled watch routine for one of their projects. Follow these steps in order. Do not skip the live test; it is what proves the routine actually works.

> Read [`PLAYBOOK.md`](PLAYBOOK.md) first for the reasoning. This file is the executable summary.

---

## Step 0 — Check your capabilities

Routines are **cloud** agents scheduled via the claude.ai Code routines system.

- **In Claude Code**: use the `/schedule` skill (or the RemoteTrigger tool it loads) to create routines directly. This is the preferred path.
- **In any other agent**: you cannot create the routine yourself. Still do everything below except the final creation step, then hand the user (a) the finished target file committed to their repo, (b) the finished prompt text, and (c) this instruction: create the routine at https://claude.ai/code/routines with that prompt, the repo as source, and the chosen schedule.

Also confirm with the user that the **Claude GitHub App** has access to the target repo (https://github.com/apps/claude → Configure). Without it, the cloud agent cannot clone or push, and routine creation fails with an authentication error.

## Step 1 — Pick the recipe

Ask the user what they want watched (or infer it from their request) and pick the closest [recipe](recipes/):

- New advisories for a topic/stack → [security-advisory-watch](recipes/security-advisory-watch.md)
- Advisories for this repo's actual dependencies → [dependency-watch](recipes/dependency-watch.md)
- Lint/audit/security gates going red → [repo-health-check](recipes/repo-health-check.md)
- A scraper/API/integration breaking → [external-service-watch](recipes/external-service-watch.md)
- Dead links / docs drifting from code → [docs-freshness-watch](recipes/docs-freshness-watch.md)

No recipe fits? Build from the [prompt skeleton](templates/routine-prompt.md) directly; keep every section of the skeleton.

## Step 2 — Create the target file

Copy [`templates/WATCH.md`](templates/WATCH.md) into the target repo (rename per the recipe, e.g. `HEALTH.md`), fill in its title and description for this project, set today's date on the **Last checked** line, and add a baseline log entry. Commit and push it. Link it from the repo's README if one exists.

**Privacy check (mandatory for public repos):** the target file and the prompt must contain no secrets, tokens, internal hostnames, or personal data. Findings + public source URLs + dates only.

## Step 3 — Write the prompt

Take the recipe's prompt and fill in every `{{PLACEHOLDER}}`: repo name, file name, project-specific search targets, stack. Keep ALL of the skeleton's standard sections; they encode the reliability lessons:

1. Defensive framing (what the routine is FOR)
2. Incremental commits (push "check in progress" first; commit+push after every finding)
3. `date -u` as step one
4. Read-the-log-first dedup
5. Verify-with-real-URL, never invent, zero findings is success
6. Append-only, one-file-only
7. Blocked-domain fallback
8. Quiet-day behavior ("checked, nothing new to report")
9. Propose-don't-self-modify for changes outside the target file

## Step 4 — Schedule it

Ask the user (or default sensibly): daily is standard; early morning in *their* timezone is best. Convert to UTC for the cron expression (minimum interval: 1 hour). Example: 7:00 Berlin summer time = `0 5 * * *`.

Create the routine (Claude Code: via `/schedule` / RemoteTrigger) with: the prompt, the target repo as the git source, the cron expression, and a sensible model (a mid-tier model like Sonnet is plenty for watch work). Environment and IDs come from the user's account at creation time; never copy IDs from documents or other people's configs.

## Step 5 — Run a live test

Trigger the routine once immediately. Then verify like an engineer, not an optimist:

- Fetch the repo: did the routine push commits? Is the target file updated correctly (date line, entries, append-only)?
- Read the run log if available. A run can die mid-way (API errors, safety flags on aggressive research phrasing, blocked domains). If it did: fix the prompt (usually reframing research defensively, see PLAYBOOK), update the routine, and test again.
- Confirm quiet-day behavior mentally: would the prompt produce a clean "nothing new" update if there were no findings?

## Step 6 — Hand over

Tell the user: what the routine does, when it runs (their local time), where the log lives, the routine's dashboard link (https://claude.ai/code/routines) for pausing or manual runs, and that interrupted runs self-heal because of incremental commits.
