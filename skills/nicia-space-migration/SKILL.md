---
name: nicia-space-migration
description: >-
  Migrate a repository's Markdown or text documents into a shared Nicia space
  and connect agents over MCP with the Nicia CLI. Use when multiple agents or
  teammates rely on the same mutable facts, rules, or source documents and
  need cited answers, review on changes, and read receipts.
license: MIT
compatibility: Requires Node.js 22+ and @nicia-ai/cli 0.2.1 or later. Applying a migration requires a Nicia organization API key (NICIA_API_KEY).
metadata:
  author: Nicia AI, Inc.
  homepage: https://nicia.ai/docs/
  cli: "@nicia-ai/cli"
  client: "@nicia-ai/client"
---

# Migrate Repo Markdown & Docs into a Nicia Space and Wire MCP

Docs go stale. Agent memory forgets. Put what your agents rely on in Nicia.

This skill migrates a repository's Markdown/documentation files into a shared, governed Nicia space and wires your coding agent (Claude Code, Cursor, or Codex) over MCP using `npx @nicia-ai/cli`.

> **Source documents stay intact.** The migration copies them into Nicia. Applying with `--connect` updates the selected client's local MCP configuration.

## When to Act, Ask, or Stop

- **Act** when the source folder (for example `docs/`, `handbook/`, or specific Markdown files) and target space handle are clear.
- **Ask exactly one concise question and wait** if choosing between multiple doc directories, space handles, or privacy scopes would materially change what gets uploaded.
- **Stop before applying** if authentication is unavailable, files are unreadable, or the selected content contains secrets or credentials. Name the blocker and the smallest recovery step.

## Step 1: Confirm Prerequisites & Scope

1. Check that Node.js 22 or later is available (`node -v`). The preview runs offline without credentials. For the live migration, use an organization API key (`nsk_…`) from **Settings → API keys** as `NICIA_API_KEY`, or enter it at the CLI's masked prompt in an interactive terminal. Keep the value out of command arguments and output.
2. Resolve and confirm out loud:
   - **Source root** (e.g., `docs/` or selected `.md` / `.mdx` / `.txt` files — start with the few documents the team actually relies on, not every archival folder).
   - **Space handle** (stable, lowercase, human-meaningful — e.g., `team-engineering` or `acme-ops`).
   - **Target MCP client** (`claude-code`, `cursor`, or `codex`).

## Step 2: Inventory Local Files (Read-Only)

Enumerate every file under the confirmed source root without modifying anything. Classify every entry into one of:
- **Included:** Markdown/text documents authorized for the space.
- **Excluded:** `.git`, `node_modules`, build outputs, `.env*`, keys/secrets, binary assets, or explicitly excluded paths.
- **Unsupported / Unreadable:** Any file that cannot be read as UTF-8 text (note it explicitly; never skip silently).

Use the CLI preview to verify which files the selected paths would upload.

## Step 3: Preview the Migration

Run the offline preview from the repo root with explicit files or folders. For example:

```bash
npx @nicia-ai/cli migrate AGENTS.md docs/ --space team-engineering --connect claude-code --dry-run
```

Show the user the planned files, estimated tokens, exclusions, target space, and client. If an excluded file falls inside a selected folder, pass explicit approved file paths and preview again. Wait for confirmation before uploading documents or changing the MCP config.

## Step 4: Apply the Migration and Connect MCP

Repeat the approved preview command with `--dry-run` removed:

```bash
npx @nicia-ai/cli migrate AGENTS.md docs/ --space team-engineering --connect claude-code
```

`migrate` opens or creates the space, uploads documents with stable IDs for repeat runs, and configures the selected MCP client after upload. Check the per-file results and the connection status. Retry failed uploads with the same paths after resolving the error. If uploads succeeded and only the connection failed, use `npx @nicia-ai/cli connect <handle> --client <client>` to retry the connection.

Check indexing before verifying retrieval. With `NICIA_API_KEY` set, poll `GET /v1/brains/<handle>/documents` for `indexed` status and report any `rejected` documents with their errors. You can also verify through the connected client's MCP tools once the imported documents are available.

For a direct integration that cannot run the CLI, the [HTTP batch fallback](references/commands-and-api.md#key-http-endpoints) documents the space and document endpoints, including batches of up to 100 documents. Use the same document IDs across retries of the fallback.

> **Tabular files (CSV/spreadsheets):** Do not upload raw spreadsheets as one prose document. Write structured rows as typed records via `POST /v1/brains/<handle>/batch` or the TypeScript client (`@nicia-ai/client`).

## Step 5: Verify with a Real Cited Answer + Receipt

Ask the space one real question the team cares about using `POST https://api.nicia.ai/v1/brains/<handle>/context` (or the connected MCP `search` + `fetch` tools):

```bash
curl -sS -X POST "https://api.nicia.ai/v1/brains/<handle>/context" \
  -H "Authorization: Bearer $NICIA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "prompt": "<one real question answered by the imported docs>" }'
```

Confirm and show the user:
1. The returned answer text.
2. At least one exact passage citation naming the imported document `id`.
3. The immutable `receipt` ID returned by Nicia (which proves what was served and lets `GET /v1/brains/<handle>/receipts/<receiptId>/now` show what changed later).

## Step 6: Optional — Extract Starter Rules/Decisions & Enable Review Mode

Documents give passages and citations; records (`decision`, `rule`, `belief`, `bet`, `note`) are what reopen automatically when a cited source document changes.

1. Offer to save 3–5 of the team's highest-stakes rules or decisions via the MCP `save` tool (each citing the exact imported document passage it rests on).
2. Offer to switch the space to `reviewed` mode once bulk onboarding is complete, so future agent writes wait in Review for a person:

```bash
curl -sS -X PATCH "https://api.nicia.ai/v1/brains/<handle>" \
  -H "Authorization: Bearer $NICIA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "reviewed" }'
```

## Final Report

Report back concisely:
- Space handle, console URL (`https://app.nicia.ai`), and MCP client(s) configured.
- Exact counts: documents imported, indexed, excluded, and any rejected/failed files with reasons.
- The verification question, exact citation, and receipt ID.
- Two clear next steps:
  1. Remind the user this is a **copy** — run both for a week, update one source document to watch dependent records reopen, and decide when to cut over.
  2. Remind them their knowledge is never locked in — a full Markdown + JSON export is available at any time from the console or API.
