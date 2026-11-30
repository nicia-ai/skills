# Nicia Agent Skills (`nicia-ai/skills`)

Docs go stale. Agent memory forgets. Put what your agents rely on in Nicia.

Official installable Agent Skills for [Nicia](https://nicia.ai) — compatible with `skills.sh`, Claude Code, Cursor, Codex, OpenCode, and any agent supporting the open Agent Skills specification.

## Install

```bash
npx skills add nicia-ai/skills
```

Or install a specific skill:

```bash
npx skills add nicia-ai/skills --skill nicia-context-audit
npx skills add nicia-ai/skills --skill nicia-space-migration
```

## Available Skills

### [nicia-context-audit](skills/nicia-context-audit/SKILL.md)

Run `npx @nicia-ai/cli audit --json` to find broken paths and scripts, stale instructions, and oversized agent context. Review the findings and choose which references to repair or which shared rules to migrate. The audit runs locally without a Nicia account.

### [nicia-space-migration](skills/nicia-space-migration/SKILL.md)

Preview the Markdown or text files you want to share, then run `npx @nicia-ai/cli migrate` to import the approved files and connect Claude Code, Cursor, or Codex over MCP. Verify retrieval with a cited answer and a read receipt.

## Prerequisites

- Node.js 22 or later and `@nicia-ai/cli` 0.2.1 or later for both skills.
- An organization API key (`nsk_…`) from **Settings → API keys** in [Nicia](https://app.nicia.ai/sign-up) to apply a migration. Export it as `NICIA_API_KEY` or enter it at the CLI's masked prompt.

## Publishing this directory to `github.com/nicia-ai/skills`

```bash
# From a fresh public repo at https://github.com/nicia-ai/skills:
cp -R tools/nicia-skills/. /path/to/nicia-ai-skills/
cd /path/to/nicia-ai-skills
git add . && git commit -m "Publish Nicia agent skills" && git push -u origin main
```

Once pushed, verify discovery and install:

```bash
npx skills add nicia-ai/skills --list
npx skills add nicia-ai/skills
```

## Links

- Site & docs: [nicia.ai/docs](https://nicia.ai/docs/)
- CLI: [`@nicia-ai/cli`](https://www.npmjs.com/package/@nicia-ai/cli)
- TypeScript client: [`@nicia-ai/client`](https://www.npmjs.com/package/@nicia-ai/client)
- License: MIT
