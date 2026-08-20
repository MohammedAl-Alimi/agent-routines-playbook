# 🔗 Recipe: Docs Freshness Watch

Watches a repo's documentation for the two ways docs die: links that stop resolving, and claims that drift away from the code. Logs a stale-doc report so fixes happen while they're still small.

**Base:** fill the [prompt skeleton](../templates/routine-prompt.md). Target file: `WATCH.md` in the docs folder or repo root (title: `🔗 Docs Freshness`). Pairs naturally with a Diátaxis-structured docs set like the one produced by a [documentation playbook](https://github.com/MohammedAl-Alimi/agent-documentation-playbook).

## Placeholder fills

| Placeholder | Value |
|---|---|
| `{{DEFENSIVE FRAMING}}` | "routine documentation maintenance: the file logs dead links and doc claims that no longer match the code" |
| `{{N}}` | 5 findings per day (cap it; a big drift dump belongs in an interactive session) |

## STEP 3 — the check (drop-in text)

```text
STEP 3 — Two passes over {{DOCS PATHS, e.g. docs/ and README.md}}:
(a) Links: extract internal links and file references; verify each internal
    link's target exists in the repo. For external links, check a rotating
    subset (~20 per run, oldest-checked first) with WebFetch; egress-blocked
    domains are recorded as UNVERIFIABLE, not dead.
(b) Drift: pick {{K, e.g. 2}} doc pages (rotate through the set across days)
    and verify their concrete claims against the code: file paths, command
    names, env var names, config keys, function/route names. A claim is DRIFTED
    only when you found the contradicting reality in the code — cite
    file:line for both sides.
0 findings is a perfectly good outcome; do not pad the report.
```

## Entry format addition

Dead link: `❌ <doc file> → <target>: not found`. Drift: `⚠ <doc file> claims "<claim>" but <code file:line> shows <reality>.` Each drift item gets `  - ⚠ PROPOSED UPDATE: <one-line doc fix>` — the routine never edits the docs themselves.

## Notes

- Rotation (subset of external links, K pages per day) keeps runs cheap and still covers everything over a week or two.
- Weekly can be enough for slow-moving repos; daily for active ones.
