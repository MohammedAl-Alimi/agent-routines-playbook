# 🕷️ Recipe: External Service Watch

Watches an external dependency your project relies on — a scraped website, a third-party API, an integration endpoint — and logs the first morning it breaks, with what changed. Built for the classic silent failure: the upstream site changed its HTML/API and your scraper has been returning junk for a week.

**Base:** fill the [prompt skeleton](../templates/routine-prompt.md). Target file: `WATCH.md` (title: `🕷️ <Service> Watch`).

## Placeholder fills

| Placeholder | Value |
|---|---|
| `{{DEFENSIVE FRAMING}}` | "routine integration monitoring: the file logs whether this project's external data sources still respond and still match the expected shape" |
| `{{RECIPE-SPECIFIC ALTERNATES}}` | the service's status page, its docs/changelog page |
| `{{N}}` | one status entry per day |

## STEP 3 — the check (drop-in text)

```text
STEP 3 — Probe each watched source and compare against the expected shape:
- {{FOR EACH SOURCE: the URL/endpoint to fetch, the request to make, and the
  EXPECTED result stated concretely — e.g. "GET <url> returns HTTP 200, JSON
  with a non-empty `results` array whose items have keys X, Y, Z" or "page
  contains a table matching selector S with > 10 rows".}}
- If the repo contains a lightweight check script ({{path}}), run it and use
  its output.
Record for each source: OK, or BROKEN with the concrete difference (status
code, missing key, empty result, changed structure). Base every claim on the
actual response you received, never on assumption. If a source is egress-
blocked in the sandbox, record UNREACHABLE-FROM-SANDBOX (not BROKEN) and move on.
```

## STEP 4 replacement — daily status entry

```text
STEP 4 — Append under `### YYYY-MM-DD` one line per source: `✅ <source>`, or
`❌ <source> — <concrete difference>`. On the first ❌ after a ✅ day, add:
`  - ⚠ BROKEN since this run: <what to look at in the repo, e.g. the parser
  for this source>`. Commit and push, then STEP 5 with 'N source(s) broken' or
'all sources OK' as the Last-checked text.
```

## Notes

- Respect the upstream: one light request per source per day, honoring robots/ToS; this is a heartbeat, not a crawler.
- If a source is consistently UNREACHABLE-FROM-SANDBOX, monitor a proxy signal instead (its status page, or your own deployed endpoint that uses it).
