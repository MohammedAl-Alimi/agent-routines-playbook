# 📐 Recipe: Docs Standards Watch

Watches the wider world for new documentation standards, style-guide updates, and technical-writing research, and logs each verified change with a concrete "update this doc" proposal. This is the inbound-knowledge counterpart to the [Docs Freshness Watch](docs-freshness-watch.md): freshness keeps docs in sync with your *code*; this keeps them in sync with the *state of the art*. Point it at a method or docs repo (for example a [documentation playbook](https://github.com/MohammedAl-Alimi/agent-documentation-playbook)) and it becomes a self-improvement loop.

**Base:** fill the [prompt skeleton](../templates/routine-prompt.md). Target file: `STANDARDS-WATCH.md` in the repo root (title: `📐 Docs Standards`).

## Placeholder fills

| Placeholder | Value |
|---|---|
| `{{DEFENSIVE FRAMING}}` | "routine documentation-quality maintenance: the file is a public log of newly published documentation standards, style-guide updates, and technical-writing research, so the project's docs can be kept current" |
| `{{N}}` | 3 findings per day (external research is noisy — cap it hard) |
| `{{RESEARCH FRAMING}}` | keep searches to authoritative primary sources (official style guides, framework sites, standards bodies, recognised docs communities); prefer changelogs, release notes, and dated posts; ignore SEO listicles and undated opinion pieces |
| `{{RECIPE-SPECIFIC ALTERNATES}}` | the source's own GitHub releases/changelog, web.archive.org snapshots, Write the Docs |

## STEP 3 — the check (drop-in text)

```text
STEP 3 — Rotate through this source list (cover a different slice each run,
oldest-checked first, ~4 sources per run) and look for anything published or
updated recently (last ~60 days) that changes documentation best practice:
- Diátaxis (diataxis.fr and its GitHub) — framework changes.
- Google developer documentation style guide; Microsoft Writing Style Guide —
  new or changed guidance.
- Write the Docs (writethedocs.org, its newsletter and talks) — emerging practice.
- Docs tooling and formats: CommonMark / GitHub-Flavored Markdown, Mermaid
  releases, OpenAPI / AsyncAPI, Docusaurus / MkDocs / Starlight release notes.
- Notable, dated research or write-ups on technical writing and AI-assisted docs.
For each candidate, confirm it is genuinely NEW relative to the log and real
(a dated page or release with a URL). A "standard" with no authoritative source
does not count. NEVER invent standards, versions, dates, or URLs. 0 findings is
a perfectly good outcome; do not pad the report.
```

## Entry format addition

Each item is one line: `📐 <source or standard> — <what changed> (<date or version>).` with the source as a markdown link, followed by an indented `  - ⚠ PROPOSED UPDATE: <which doc or section to change, and how, in one sentence>`. The routine logs and proposes only; it never edits the docs it is proposing changes to (see propose-don't-edit in the [playbook](../PLAYBOOK.md)).

## Notes

- **Weekly beats daily here.** Documentation standards move slowly; a daily run mostly logs "nothing new". Weekly keeps the signal-to-noise high.
- **The apply step is deliberately separate.** This routine surfaces and proposes; turning a proposal into a change is a reviewed pull request. Do that in an interactive session, or with a companion "apply proposals" routine that opens a PR — never let an unattended agent rewrite your method docs directly.
- **Self-improving loop.** Aim it at the repo that holds your documentation *method* (a documentation playbook, a style guide, a docs handbook) and it keeps the method itself current, not just one project's pages.
- Keep the watched source list in the target file's header, so anyone can see and edit what is being tracked.
