# Quick Start

## 30-Second Setup

```bash
pip install sqac                  # core
pip install sqac[mcp]             # + MCP server
pip install sqac[all]             # everything
```

## Option A: Auto-build from your project (recommended)

```bash
sqac init .                      # build cartridge from project
sqac search "how does auth work"  # search it
sqac track . --interval 5        # realtime tracking
```

## Option B: Manual (teach individual facts)

```bash
sqac teach "our deploys are ARM64 only" --key deployment
sqac search "what do we deploy?"
sqac pack rules.txt -o rules.sqac
```

## Option C: Python API

```python
from sqac import SqacStore

store = SqacStore()
store.add("Team Atlas maintains the payments service", key="payments ownership")
store.save("team.sqac")

# Restart, reload — still knows
store = SqacStore.load("team.sqac")
store.search("who owns the payments system?")
```

## Option D: MCP Server (for LLM integration)

```bash
sqac mcp setup --dir ~/.sqacm --host all
# Restart your LLM client (Claude Desktop, Cursor, etc.)
```

## Vault (secrets)

```bash
sqac vault init
echo "sk-..." | sqac vault put openai --type secret --allowed-host api.openai.com
sqac vault exec --env OPENAI_API_KEY=vault:openai -- curl https://api.openai.com/v1/models
```

## Agent (persona)

```bash
sqac agent init atlas --role assistant
sqac agent set identity "I am Atlas"
sqac agent bootstrap
```
