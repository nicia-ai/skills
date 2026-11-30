---
name: nicia-context-audit
description: Audit a local repository's agent instructions for dead paths, missing scripts, token bloat, and staleness. Use when CLAUDE.md, AGENTS.md, or SKILL.md points agents at missing files or no longer matches the code.
license: MIT
compatibility: Requires Node.js 22+ and @nicia-ai/cli 0.2.1 or later. Git history improves staleness checks.
metadata:
  author: Nicia AI, Inc.
  homepage: https://nicia.ai/docs/
  cli: "@nicia-ai/cli"
---

# Audit Agent Instructions

## Run the audit

From the requested repo root, run the read-only local scan:

```bash
npx @nicia-ai/cli audit --json
```

You can pass one repository path before `--json` to audit a different checkout. The audit needs no Nicia credentials. If the command fails, report the error so the user can distinguish a failed scan from a clean report.

## Summarize the report

Use `filesScanned.length`, `summary.byRule`, and `findings` to report the scope, counts, and a few actionable examples with `file:line` and evidence. Include zero counts when appropriate.

- **Dead paths (`dead-path`)** — identify the missing path and its instruction file. Check for a move or a generated target before recommending a change.
- **Dead scripts (`dead-script`)** — identify the unresolved command and check the relevant package or workspace scripts.
- **Token bloat (`context-bloat`)** — report `summary.totalAlwaysLoadedTokens` and the largest flagged instructions. Token counts are estimates, and loading varies by client.
- **Staleness (`stale-against-code`)** — cite the available Git evidence and check whether the guidance still matches the code. Mention shallow or missing history when it limits this check.

## Offer a next step

- **Fix broken references locally.** Verify replacement paths and commands against the repo, edit the relevant instructions with the user's approval, and rerun the audit to check the findings.
- **Migrate shared rules into Nicia.** Identify the files with rules multiple agents rely on. Use the [migration skill](../nicia-space-migration/SKILL.md) to preview the selection and confirm the destination before uploading. If the skill is missing, install it with `npx skills add nicia-ai/skills --skill nicia-space-migration`.
