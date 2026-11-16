# MCP Server

SQAC's MCP server exposes memory, code intelligence, vault, and agent tools to any MCP-compatible client.

## Setup

```bash
pip install sqac[mcp]
sqac mcp setup --dir ~/.sqacm --host all
```

## Configuration

Environment variables:
- `SQAC_MEM_DIR`: memory directory (default `~/.sqacm`)
- `SQAC_SEMANTIC`: `1` to enable semantic tier (default), `0` for lexical only
- `SQAC_VAULT_PASSPHRASE`: vault passphrase for headless operation
- `SQAC_AGENT`: `0` to disable agent bootstrap injection

## Memory Tools

| Tool | Purpose |
|------|---------|
| `mem_bootstrap` | Cross-CLI context recovery |
| `mem_search` | Fuzzy/semantic recall |
| `mem_write` | Store facts/skills/docs |
| `mem_checkpoint` | Task handoff |
| `mem_sparsify` | DMS eviction |
| `mem_observe` | Record conversation turns |
| `mem_recall` | Recent work recall |

## Code Intelligence Tools

| Tool | Purpose |
|------|---------|
| `ast_init` | Build code graph index |
| `ast_explore` | Symbol definition + callers + callees |
| `ast_blast` | Blast radius analysis |
| `ast_callers` | Who calls this symbol? |
| `ast_callees` | What does this symbol call? |
| `ast_search` | Fuzzy symbol search |
| `ast_stats` | Graph statistics |

## Vault Tools (reference-only)

| Tool | Purpose |
|------|---------|
| `vault_list` | List entries (metadata only) |
| `vault_meta` | Get entry metadata |
| `vault_http` | Proxy HTTP request with secret |
| `vault_audit` | Read audit log |

**Deliberately absent:** `vault_get`, `vault_resolve`, `vault_put`, `vault_exec`

## Agent Tools

| Tool | Purpose |
|------|---------|
| `agent_list` | List agents |
| `agent_use` | Set active agent |
| `agent_show` | Show bootstrap packet |
| `agent_bootstrap` | Get bootstrap packet |
| `agent_update` | Update agent state |
| `agent_done` | Mark goal/decision done |
| `agent_search` | Search agent memory |
