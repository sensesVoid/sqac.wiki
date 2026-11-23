# MCP Server

SQAC's memory MCP server exposes memory + task tools to any MCP-compatible client.

## Setup

```bash
pip install sqac[mcp]
sqac mcp setup --dir ~/.sqacm --host all
```

## Configuration

Environment variables:
- `SQAC_MEM_DIR`: memory directory (default `~/.sqacm`)
- `SQAC_SEMANTIC`: `1` to enable semantic tier (default), `0` for lexical only
- `SQAC_PROJECT`: default project key for task/continuity tools
- `SQAC_ATTENTION_TURNS`: attention-block refresh cadence (default `5`)
- `SQAC_SESSION_FLUSH_TURNS` / `SQAC_SESSION_FLUSH_SECS`: session-save debounce (default `10` / `60`)
- `SQAC_AGENT`: `0` to disable agent bootstrap injection
- `SQAC_VAULT_PASSPHRASE`: vault passphrase for headless operation

## Memory Tools (18 tools + 1 resource)

| Tool | Purpose |
|------|---------|
| `mem_bootstrap` | Cross-CLI context recovery (project, goal, host, checkpoints, recent exchanges, attention block) |
| `mem_checkpoint` | Task handoff + checkpoint turn marker |
| `mem_observe` | Record conversation turns (debounced session saves) |
| `mem_search` | Fuzzy/semantic recall across the rack |
| `mem_get` | O(1) exact entry lookup by `mem_id` |
| `mem_write` | Store facts/skills/docs (auto-routes by kind) |
| `mem_recall` | Recent work recall (text) |
| `mem_recall_detailed` | Recent exchanges with `mem_id`/`mem_ids` (JSON) |
| `mem_graduate` | Promote stable session findings into durable facts |
| `mem_sparsify` | DMS eviction of cold exchanges |
| `mem_swap` | Hot-swap the active cartridge |
| `mem_save` | Persist all cartridges + session |
| `mem_stats` | Cartridge + session statistics |
| `mem_cartridge_create` / `mem_cartridge_list` | Manage cartridges in the rack |

Resource: `memory://context` — text rendering of the continuity packet.

## Task Tools (v1.4.0)

| Tool | Purpose |
|------|---------|
| `task_add` | Add a current/pending task (per-project; response carries the refreshed attention block) |
| `task_done` | Graduate a task to a durable fact, preserving its mem_id (rejects cross-project ids) |
| `task_list` | List tasks for the active project, current first |

## Agent / Vault / Secret / Cloud / AST Tools

These live in separate MCP servers, not `sqac-mcp`:
- **Agent** (`sqac/agent_mcp.py`): `agent_list`, `agent_use`, `agent_show`, `agent_bootstrap`, `agent_update`, `agent_done`, `agent_search`
- **Vault** (`sqac/vault_mcp.py`, reference-only): `vault_list`, `vault_meta`, `vault_http`, `vault_audit`
- **Secret** (`sqac/secret_mcp.py`, reference-only): `secret_list`, `secret_meta`
- **Cloud** (`sqac/cloud_mcp.py`): `cloud_status`, `cloud_sync`
- **Code graph** (`sqac/graph_mcp.py`): `ast_init`, `ast_explore`, `ast_blast`, `ast_callers`, `ast_callees`, `ast_search`, `ast_stats`

## Attention block

The `[SQAC attention | turn N]` block (Current/Pending tasks with mem_ids) is injected:
- Every `SQAC_ATTENTION_TURNS` (default 5) turns via `mem_observe`
- Always current in `mem_bootstrap` and the `memory://context` resource

See [docs/ATTENTION.md](https://github.com/sensesVoid/sqac/blob/main/docs/ATTENTION.md) for the full design.