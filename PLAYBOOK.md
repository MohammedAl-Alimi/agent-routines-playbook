# The Playbook

The anatomy of a reliable scheduled routine, and the lessons that came from real runs. If [`AGENT-INSTRUCTIONS.md`](AGENT-INSTRUCTIONS.md) is the *what*, this is the *why*.

---

## 1. The core idea: one file, one schedule, one self-contained prompt

A routine has three parts, and each one exists to make the automation trustworthy:

**The target file.** The routine owns exactly one file in the repo (by convention `WATCH.md`, or `HEALTH.md` for health checks). Everything it learns goes there; nothing else in the repo is ever touched. This caps the blast radius: the worst a misbehaving run can do is write a bad log entry, which the next human (or agent) review catches. The file always carries a `**Last checked:**` line at the top, so "the routine ran and found nothing" is visibly different from "the routine stopped running."

**The schedule.** A cron expression, always in UTC, minimum interval 1 hour. Daily at a fixed early-morning hour is the sweet spot for watch routines; the reader gets a fresh log with their coffee.

**The prompt.** The routine's agent starts with *zero* context: no conversation history, no memory, no idea what the repo is. The prompt must therefore be fully self-contained: what the repo is, what the file is, what to research, how to verify, how to write, how to commit. Writing this prompt well is 90% of the work, which is why the [templates](templates/) and [recipes](recipes/) in this playbook are mostly prompts.

## 2. The lessons (each one was learned the hard way)

### Commit incrementally, not at the end
Cloud runs can be interrupted: API errors, safety-system flags, timeouts. A routine that researches for ten minutes and commits once at the end loses everything when interrupted. The fix that works: push a "check in progress" update to the Last-checked line *first*, then commit and push after *every* verified finding. An interrupted run then leaves a correct partial log, and the next day's run continues cleanly.

### Frame research defensively, not offensively
If your routine researches security topics, phrase its searches around **advisories, patches, and fixed versions**, never around exploitation techniques or proof-of-concept details. Model safety systems (correctly) scrutinize exploit-flavored research, and a flagged request kills the run. An advisory-framed prompt gets the same useful facts (what was vulnerable, which versions, what fixes it) without tripping anything.

### Expect blocked domains
Cloud sandboxes run behind an egress proxy and some domains will be unreachable. The prompt must say: if a domain is blocked, don't retry it; verify through an alternate source (GitHub advisories, NVD, the project's releases page). Otherwise a run burns its budget hammering a wall.

### The log is append-only
The routine may append entries and update the Last-checked line, nothing else. It never rewrites or deletes existing entries, so history is trustworthy and diffs stay tiny. Dedup instructions matter: the prompt tells the agent to read the whole log first and never re-add an item it already logged, even reworded.

### Anchor time explicitly
The agent must run `date -u +%Y-%m-%d` as its first step and use that value everywhere. Models guess dates badly, and a wrong date corrupts the log's chronology.

### Zero findings is success
Say it in the prompt, in exactly those words. Otherwise the agent feels pressure to produce *something* and starts stretching weak or stale items into "findings." The quiet-day behavior (bump the Last-checked line with "checked, nothing new to report") makes an honest empty result visible and cheap.

### Never invent, always link
Every logged item carries a real URL the agent actually verified. The prompt forbids invented CVE numbers, statistics, and links outright. A watch log is only worth keeping if every line in it is checkable.

### Propose, don't self-modify
If a finding implies the repo's own content should change (a rule, a doc, a config), the routine flags it in the log (`⚠ PROPOSED UPDATE: ...`) for review; it does not edit those files itself. Scheduled unattended writes stay confined to the one file humans expect to churn.

## 3. Privacy and safety for public repos

- The routine config (environment IDs, trigger IDs, connector IDs) is account-specific; it lives in your routines dashboard, **never committed to the repo**. This playbook's templates use placeholders only.
- The target file must contain only public information: findings, sources, dates. No tokens, no internal hostnames, no personal data. If the watched thing is private (say, an internal service), keep that repo private.
- The cloud agent pushes with the GitHub App's credentials; you grant it access per-repo. Give it only the repos that have routines.

## 4. When a routine is the wrong tool

- **Sub-hourly checks** — routines have a 1-hour minimum interval; real-time alerting belongs in a proper monitor.
- **Tasks needing your local machine** — cloud runs can't reach local files, local services, or local env vars.
- **Anything with destructive writes** — a routine should append and report. Deploys, deletions, and migrations deserve a human in the loop.
- **One-off tasks** — routines also support run-once-at-a-time scheduling, but if it's truly one-off and now, just do it in a normal session.
