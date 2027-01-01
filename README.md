# Coldgate MCP Server (`coldgate mcp`)

Official local `stdio` Model Context Protocol (MCP) server shipped inside the **[Coldgate CLI (`coldgate` on npm)](https://www.npmjs.com/package/coldgate)** for **[Coldgate](https://coldgate.dev/?utm_source=mcp_directory&utm_medium=organic&utm_campaign=directory&utm_content=readme)**.

Coldgate verifies an AI coding agent's "tests pass" claim on the developer's machine before a turn ends: running your approved Vitest, Jest, or pytest suite, hard-blocking test tampering locally at $0 (Local Shield), checking PostgreSQL migrations and Row Level Security in an isolated local `postgres:17-alpine` container, and issuing commit-bound Ed25519 Proof Receipts.

## Install & Connect

### Automatic setup for Claude Code & Codex (recommended)

```bash
npm i -g coldgate
coldgate connect --global --client all
```

### Standard MCP client configuration (`stdio`)

```json
{
  "mcpServers": {
    "coldgate": {
      "command": "npx",
      "args": ["-y", "coldgate", "mcp"]
    }
  }
}
```

## Tools (6 local MCP tools)

| Tool | Read-only | Purpose |
|---|---|---|
| `coldgate_verify` | Yes | Verify the approved test suite or Postgres-only migrations, run eligible Proof Runs, and record the receipt and saves. Works offline via Local Shield ($0). |
| `coldgate_status` | Yes | Read receipt freshness and current Stop-hook findings without running tests. |
| `coldgate_saves` | Yes | Summarize local verification history and confirmed fixes over the last N days (default 7). |
| `coldgate_diffs` | Yes | Inspect local blocked changes and their fixes. |
| `coldgate_dossier` | Yes | Read local evidence for an active task or milestone (when `.coldgate/tasks/ACTIVE` exists). |
| `coldgate_resume` | No | Resume an active task, reconcile pending decisions, and refresh local views. |

## Links

- Website & 90-second interactive demo (no signup): https://coldgate.dev/?utm_source=mcp_directory&utm_medium=organic&utm_campaign=directory&utm_content=readme
- Recorded evidence & benchmarks: https://coldgate.dev/live
- CLI package on npm: https://www.npmjs.com/package/coldgate
- Official Agent Skill (`skills.sh`): https://github.com/ColdGateDev/skills (`npx skills add ColdGateDev/skills`)
- Official GitHub Action: https://github.com/marketplace/actions/coldgate-verify