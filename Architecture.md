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
- DMS (Dynamic Memory Sparsification): evicts cold entries

### Cartridge Rack (`sqac/rack.py`)
Manages multiple cartridges as one hot-swappable set:
- Register/load/unload named cartridges
- Cross-cartridge search with cartridge tagging
- Kind-based routing (facts → facts/, skills → skills/, docs → docs/)
- Auto-split at capacity threshold
- Type-based isolation (vault/agent excluded from default search)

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
- Active agent tracking

### MCP Server (`sqac_mcp.py`)
Exposes memory + code intelligence + vault + agent tools via MCP protocol.

### HTTP API Server (`sqac/server.py`)
FastAPI-based REST API with 3D graph visualization.

## File Format Versions

| Version | Features |
|---------|----------|
| v1 | Hex-encoded auxiliary vectors |
| v2 | Raw binary vector blocks (FLAG_BINVEC) |
| v3 | Knowledge kind in flags (fact/skill/doc/turn) |
| v4 | LZ4 compression on binvec blocks |
| v5 | Vault cartridges (encrypted entries, FLAG_ENCRYPTED) |

## Storage Layout

```
~/.sqacm/
├── facts/          # fact cartridges
├── skills/         # skill cartridges
├── docs/           # documentation cartridges
├── agents/         # agent cartridges
├── vaults/         # vault cartridges
├── session.sqac    # session memory
├── continuity.json # cross-CLI continuity
├── agent_active    # active agent name
└── vault-audit.jsonl # vault audit log
```
