# Architecture

## Overview

SQAC (Symbolic Query Addressable Cartridge) is a portable memory system for LLMs. Knowledge is stored in binary `.sqac` files that any LLM can read at runtime.

## Core Components

### Cartridge (`.sqac` file)
A self-contained binary file containing:
- **Header**: magic, version, dims, vocab fingerprint, cartridge type
- **Vocab**: encoder's atom table (token → index)
- **Entries**: packed key bits + payload (plaintext or encrypted)
- **Ext blocks**: forward-compatible extensions

### Store (`sqac/store.py`)
`SqacStore` is the in-memory representation:
- Exact lookup via normalized key → O(1) dict
- Fuzzy fallback via BSC key → XOR + popcount scan
- Semantic tier (optional): MiniLM or static quantized embeddings
- **Canonical `mem_id`** (v1.4.0): every entry gets a stable ULID in `meta`; store-level `_id_index` gives O(1) `get(mem_id)`; upserts tombstone the old same-key entry so the old id is an honest miss
- **Kind taxonomy**: `generic | fact | skill | doc | turn | task` (v1.4.0 adds `task`); `kind=task` entries are excluded from ordinary search
- DMS (Dynamic Memory Sparsification): evicts cold entries

### Cartridge Rack (`sqac/rack.py`)
Manages multiple cartridges as one hot-swappable set:
- Register/load/unload named cartridges
- Cross-cartridge search with cartridge tagging
- Kind-based routing (`fact`→`facts`, `skill`→`skills`, `doc`→`docs`, `task`→`tasks`)
- Auto-split at capacity threshold
- `get_by_mem_id()` cross-cartridge exact lookup
- Type-based isolation (vault/agent excluded from default search)

### Tasks (`sqac/tasks.py`, v1.4.0)
Per-project current/pending task state in the `tasks.sqac` cartridge:
- `TaskManager.add/list/done` — `done()` graduates a task to a durable `kind=fact` memory preserving its mem_id, and rejects cross-project ids
- Tasks are working memory, not knowledge: excluded from ordinary search; `task_list` and the attention block are their surface

### Attention (`sqac/attention.py`, v1.4.0)
The `[SQAC attention | turn N]` block — Current (5) + Pending (10) task lines, each with its mem_id, hard-capped at ≤150 tokens (100-char line cap):
- Injected every `SQAC_ATTENTION_TURNS` (default 5) turns on the middleware, MCP, and HTTP surfaces
- Derived fallback with no explicit tasks: Current = continuity goal, Pending = session turns after the latest checkpoint

### Session memory (`sqac/offloader.py`)
- Rolling 8-turn window (`ContextOffloader`); oldest complete exchanges are distilled into the `session.sqac` bucket
- Debounced saves (default every 10 turns / 60 s; `SQAC_SESSION_FLUSH_TURNS`/`SECS`)
- DMS utility scoring (salience, frequency, recency); `mem_sparsify` demotes cold exchanges to durable tier
- Checkpoint turn marker (v1.4.0): `mem_checkpoint` records the turn; the attention fallback only shows post-checkpoint turns

### Vault (`sqac/vault.py`)
Encrypted secret/PII storage:
- AES-256-GCM per entry
- DEK wrapped by OS keychain or Argon2id passphrase
- Reference-only: `vault:NAME` syntax, resolved via exec or HTTP proxy
- No MCP tool returns plaintext

### Agent (`sqac/agent.py`)
Persona + working state:
- Sections: identity, instruction, preference (singletons), goal, decision, note (lists)
- Bootstrap packet generation with character budget
- Active agent tracking; schema v2 adds model-profile binding and `allowed_tools`

### MCP Server (`sqac_mcp.py`)
18 memory/task tools (bootstrap, checkpoint, observe, search, get, write, recall, recall_detailed, graduate, sparsify, swap, save, stats, cartridge_create/list, task_add/done/list) plus the `memory://context` resource and cross-CLI continuity. Agent, vault, secret, cloud, and AST tools live in separate MCP servers (`sqac/agent_mcp.py`, `sqac/vault_mcp.py`, `sqac/secret_mcp.py`, `sqac/cloud_mcp.py`, `sqac/graph_mcp.py`).

### HTTP API Server (`sqac/server.py`)
FastAPI-based REST API: rack search/trace, session lifecycle, `GET /entries/{mem_id}`, `GET /attention`, agents, events SSE, dashboard + 3D graph.

## File Format Versions

| Version | Features |
|---------|----------|
| v1 | Hex-encoded auxiliary vectors |
| v2 | Raw binary vector blocks (FLAG_BINVEC) |
| v3 | Knowledge kind in flags (fact/skill/doc/turn) |
| v4 | LZ4 compression on binvec blocks; default WRITE_VERSION for memory/agent cartridges |
| v5 | Vault cartridges (encrypted entries, FLAG_ENCRYPTED) |

mem_id (v1.4.0) rides inside entry `meta` — no format bump, old readers ignore the key, old cartridges backfill on load.

## Storage Layout

```
~/.sqacm/
├── facts/          # fact cartridges
├── skills/         # skill cartridges
├── docs/           # documentation cartridges
├── agents/         # agent cartridges
├── vaults/         # vault cartridges
├── tasks.sqac      # per-project task state (v1.4.0)
├── session.sqac    # session memory (context offloader bucket)
├── continuity.json # cross-CLI continuity
├── agent_active    # active agent name
└── vault-audit.jsonl # vault audit log
```