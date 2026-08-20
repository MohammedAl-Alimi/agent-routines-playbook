# 📦 Recipe: Dependency Watch

Watches for advisories affecting **this repo's actual dependencies** — more targeted than a general security watch, because it reads the lockfile first and only reports what the project really uses.

**Base:** fill the [prompt skeleton](../templates/routine-prompt.md). Target file: `WATCH.md` (title: `📦 Dependency Watch`).

## Placeholder fills

| Placeholder | Value |
|---|---|
| `{{DEFENSIVE FRAMING}}` | "defensive maintenance work: the file logs published advisories and patch versions for this project's own dependencies so maintainers can update promptly" |
| `{{RECIPE-SPECIFIC ALTERNATES}}` | github.com/advisories, nvd.nist.gov, the package's repo releases page |
| `{{N}}` | 5 |

## STEP 3 — the check (drop-in text)

```text
STEP 3 — First, enumerate the project's real dependencies: read the manifest
and lockfile ({{package.json + lockfile / pyproject.toml / go.mod ...}}) and
run the ecosystem's audit command ({{`npm audit --json` / `pnpm audit --json` /
`pip-audit` ...}}) if available in the sandbox. Then, for the direct
dependencies and any audit hits, check for advisories published in roughly the
last 7 days: GitHub Security Advisories for the package, its releases page,
NVD. For each hit, record: package, affected versions, the version THIS repo
uses (from the lockfile), and the fixed version. Only include items you
verified with a real URL or actual audit output. NEVER invent CVE numbers or
versions. 0 findings is a perfectly good outcome.
```

## Entry format addition

Each finding bullet should read: `**<package>@<version-in-repo>** — <advisory id>: <one sentence>; fixed in <version>. [source](url)` plus, when the repo version is affected: `  - ⚠ PROPOSED UPDATE: bump <package> to <fixed version>.`

## Notes

- The routine **reports** the needed bump; it does not edit the manifest or lockfile (that's a change a human or interactive session makes, tested).
- If the audit command isn't available in the sandbox, the prompt's advisory checks still work; the audit is a bonus, not a dependency.
