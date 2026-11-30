# Nicia CLI & HTTP API Quick Reference

In the HTTP API, spaces are addressed under `/v1/brains/{handle}`.

## CLI Commands (`@nicia-ai/cli`)

```bash
# Connect a coding agent to a space (creates the space if absent)
npx @nicia-ai/cli connect <handle> --client claude-code
npx @nicia-ai/cli connect <handle> --client cursor
npx @nicia-ai/cli connect <handle> --client codex

# Preview MCP config changes without writing files
npx @nicia-ai/cli connect <handle> --dry-run
npx @nicia-ai/cli connect <handle> --print

# List and inspect spaces
npx @nicia-ai/cli spaces
npx @nicia-ai/cli spaces --json
npx @nicia-ai/cli space create <handle> --name "Acme Ops" --mode reviewed
npx @nicia-ai/cli space info <handle>
```

Environment variables:
- `NICIA_API_KEY`: organization management key (`nsk_…`), sent as `Authorization: Bearer`. Never pass secrets in CLI flags.
- `NICIA_API_URL`: optional base URL override (defaults to `https://api.nicia.ai`).
- `NICIA_ORG_ID`: optional organization ID if the management key is not bound to one organization.

## MCP Tools (Exposed After `connect`)

The Nicia MCP server (`https://api.nicia.ai/mcp/brains` or `/mcp/brains/<handle>`) exposes five tools:
- `search` — semantic + structured search across records and documents
- `fetch` — read a specific record or document passage by ID/anchor
- `save` — save or update records (`decision`, `rule`, `belief`, `bet`, `note`, or custom kinds) with passage citations
- `import` — import source text/documents into the space
- `delete` — delete a record (routed through review when governed)

## Key HTTP Endpoints

Base URL: `https://api.nicia.ai`
Auth header: `Authorization: Bearer $NICIA_API_KEY` (never `x-api-key`).

1. **Create or update a space (idempotent):**
   `PUT /v1/brains/{handle}`
   Body: `{ "name": "Acme Ops", "purpose": "...", "mode": "open" }`
2. **Upsert documents (batches of up to 100):**
   `POST /v1/brains/{handle}/documents`
   Body:
   ```json
   {
     "documents": [
       {
         "id": "handbook/onboarding.md",
         "title": "Onboarding Guide",
         "text": "# Onboarding Guide\n...",
         "occurredAt": "2026-11-29T00:00:00Z",
         "metadata": { "sourcePath": "handbook/onboarding.md" }
       }
     ]
   }
   ```
3. **Check indexing status:**
   `GET /v1/brains/{handle}/documents`
4. **Retrieve cited context + receipt:**
   `POST /v1/brains/{handle}/context`
   Body: `{ "prompt": "What is our refund approval policy?" }`
5. **Check what changed since a receipt:**
   `GET /v1/brains/{handle}/receipts/{receiptId}/now`
6. **Switch space admission mode:**
   `PATCH /v1/brains/{handle}`
   Body: `{ "mode": "reviewed" }`

## TypeScript Client (`@nicia-ai/client`)

For backend/product integrations (zero runtime dependencies, OpenAPI-generated wire types):

```bash
npm install @nicia-ai/client
```

```ts
import { NiciaOrgClient, NiciaSpaceClient } from "@nicia-ai/client";
```

Full API reference: https://nicia.ai/docs/reference/ · OpenAPI JSON: https://nicia.ai/docs/openapi.json
