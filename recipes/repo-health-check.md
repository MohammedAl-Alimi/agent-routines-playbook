# 🩺 Recipe: Repo Health Check

Runs the repo's own quality and security gates daily and logs pass/fail, so silent rot (a lint rule drifting red, a failing test on main, a security grep suddenly matching) gets caught the morning it happens instead of at the next release.

**Base:** fill the [prompt skeleton](../templates/routine-prompt.md). Target file: `HEALTH.md` (same structure as the [WATCH template](../templates/WATCH.md), title `🩺 Repo Health`). Tools: this recipe usually needs **no web tools** — drop WebSearch/WebFetch from the allowlist.

## Placeholder fills

| Placeholder | Value |
|---|---|
| `{{DEFENSIVE FRAMING}}` | "routine maintenance: the file is a daily pass/fail log of this repo's own quality and security gates" |
| `{{N}}` | one summary entry per day (this recipe logs a status line, not findings) |

## STEP 3 — the check (drop-in text)

```text
STEP 3 — Run the repo's gates and capture real output (never guess a result):
- Install deps with the frozen lockfile ({{`npm ci` / `pnpm i --frozen-lockfile` ...}}).
- Run: {{LIST THE COMMANDS: lint, typecheck, test, audit — e.g. `npm run lint`,
  `npx tsc --noEmit`, `npm test`, `npm audit --audit-level=high`}}.
- Run the security greps: {{e.g. grep for `dangerouslySetInnerHTML`,
  `USING (true)`, `Access-Control-Allow-Origin: *`, `Math.random()` near
  token/secret code, service-role keys outside server-only modules}}.
Record for each gate: PASS or FAIL, and on FAIL the first relevant lines of
output. A gate that cannot run in the sandbox (missing service, needs network)
is recorded as SKIPPED with the reason, never as PASS.
```

## STEP 4 replacement — daily status entry

Instead of per-finding commits, this recipe appends **one entry per day**:

```text
STEP 4 — Append under `### YYYY-MM-DD` one line per gate: `✅ lint`, `❌ test —
<first failing test + one-line error>`, `⏭️ audit — SKIPPED (<reason>)`. If any
gate is ❌ that was ✅ in the previous entry, add: `  - ⚠ REGRESSION since
<date>: <gate>`. Commit and push after writing the entry, then do STEP 5 with
'N gate(s) red' or 'all gates green' as the Last-checked text.
```

## Notes

- This is the cheapest recipe to run and the fastest to pay off; pair it with the [pre-deploy checklist idea from a security playbook](https://github.com/MohammedAl-Alimi/agent-security-playbook) if the repo has one.
- Keep the command list short and deterministic; flaky gates make the log cry wolf.
