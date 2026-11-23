# SQAC — Symbolic Query Addressable Cartridge

**Give your LLM a memory it can carry in a file.**

One `.sqac` file. Any LLM. Facts and skills that persist, survive restarts, and swap in milliseconds — no retraining, no database, no GPU.

## What SQAC Does

SQAC turns knowledge into a portable file that any LLM can read at runtime. Think of it as a USB drive for your LLM's brain:

1. **You put knowledge in** — teach facts, pack rulebooks, or auto-extract from code
2. **SQAC stores it** — in a binary cartridge with hyperdimensional addresses (XOR + popcount, no floats)
3. **LLM reads it at query time** — SQAC retrieves the relevant facts, injects them into the prompt

## Key Features

- **Portable memory**: `.sqac` files work with any LLM, any tool, any machine
- **No retraining**: knowledge is injected at runtime, not baked into weights
- **Millisecond swap**: hot-swap cartridges without restarting
- **Hyperdimensional addresses**: XOR + popcount similarity, no float math in the hot path
- **Canonical `mem_id`**: every entry carries a stable ULID — O(1) `mem_get` / `sqac get` / `GET /entries/{mem_id}` (v1.4.0)
- **Attention block**: compact `[SQAC attention | turn N]` Current/Pending task state re-injected every N turns (v1.4.0)
- **Per-project tasks**: `task_add` / `task_done` / `task_list`, excluded from ordinary search; done tasks graduate to facts (v1.4.0)
- **Cross-CLI continuity**: shared memory across opencode, Claude Code, Codex, Cursor — `mem_bootstrap` / `mem_checkpoint` hand off the project goal, host, and checkpoint trail
- **Encrypted vault**: store secrets/PII as AES-256-GCM ciphertext
- **Agent personas**: persona + working state in portable cartridges
- **Code graph**: tree-sitter based code intelligence (callers, callees, blast radius)
- **3D visualization**: interactive hyperdimensional graph of cartridge entries

## Quick Links

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Architecture](Architecture)
- [Cartridge Types](Cartridge-Types)
- [Vault](Vault)
- [Agent](Agent)
- [MCP Server](MCP-Server)
- [CLI Reference](CLI-Reference)
- [Graph Visualization](Graph-Visualization)

## Status

Current: **1.4.0** — 586 tests passing. (1.4.1 spec-compliance + cleanup in flight, PR #38.)

- PyPI: https://pypi.org/project/sqac/
- GitHub: https://github.com/sensesVoid/sqac
- Releases: https://github.com/sensesVoid/sqac/releases