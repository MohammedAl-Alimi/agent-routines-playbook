# 🛡️ Recipe: Security Advisory Watch

Watches for new security advisories, patches, and incidents relevant to a topic or stack, and logs verified items daily. This is the original, battle-tested recipe; its live output is the [AI Security Watch](https://github.com/MohammedAl-Alimi/agent-security-playbook/blob/main/WATCH.md).

**Base:** fill the [prompt skeleton](../templates/routine-prompt.md) with the values below. Target file: `WATCH.md` from the [template](../templates/WATCH.md).

## Placeholder fills

| Placeholder | Value |
|---|---|
| `{{TITLE}}` | `🔭 <Topic> Security Watch` |
| `{{DEFENSIVE FRAMING}}` | "DEFENSIVE security work: the repo is a public playbook/log that helps developers protect their apps, and WATCH.md is its news log of published vendor advisories and patches" |
| `{{RESEARCH FRAMING}}` | Keep the skeleton's advisory-and-patch-focused wording **verbatim**. This is the section that keeps safety systems from flagging the run. |
| `{{RECIPE-SPECIFIC ALTERNATES}}` | github.com/advisories, nvd.nist.gov, the project's GitHub releases page |
| `{{N}}` (max items/day) | 5 |

## STEP 3 — the check (drop-in text)

```text
STEP 3 — Check sources with WebSearch/WebFetch, favoring official ones: GitHub
Security Advisories for {{LIST YOUR STACK'S KEY PACKAGES/FRAMEWORKS}}; recent
registry advisory/incident reports from registry maintainers or national CERTs;
new releases/patch notes of those projects; reputable security press summaries
of incidents affecting {{YOUR TOPIC, e.g. "AI-built apps"}} (data exposure from
missing access controls, leaked keys, malicious packages). Suitable searches:
'{{FRAMEWORK}} security release', 'GitHub advisory {{PACKAGE}}', 'npm registry
security incident advisory', '{{TOPIC}} data exposure report'. Only include
items from roughly the last 7 days that you verified with a real URL. NEVER
invent CVE numbers, incidents, statistics, or URLs. 0 findings is a perfectly
good outcome.
```

## Notes

- If the repo has rule/guideline chapters, keep the skeleton's `⚠ PROPOSED UPDATE` line and reference the chapter numbering (e.g. `⚠ PROPOSED RULE UPDATE (chapter NN): ...`).
- Daily is the right cadence; advisory volume rarely justifies more.
- Expect some security-press domains to be egress-blocked in the sandbox; the alternates above cover verification.
