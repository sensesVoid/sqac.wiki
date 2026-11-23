# Agent

SQAC's agent cartridge stores persona + working state in a portable `.sqac` file.

## Quick Start

```bash
# Create an agent
sqac agent init atlas --role assistant

# Set persona
sqac agent set identity "I am Atlas, a helpful assistant"
sqac agent set instruction "Be concise and accurate"
sqac agent set preference "User prefers dark mode"

# Track goals
sqac agent set goal "Migrate auth to OIDC" --priority 2
sqac agent note "Discussed PKCE flow"

# Mark done
sqac agent done "Migrate auth to OIDC"

# Bootstrap (get context packet)
sqac agent bootstrap

# Search agent memory
sqac agent search "auth migration"

# Switch agents
sqac agent init nova --role researcher
sqac agent use nova
```

## Sections

| Section | Type | Semantics |
|---------|------|-----------|
| identity | singleton | Who the agent is |
| instruction | singleton | How the agent should behave |
| preference | singleton | User preferences |
| goal | list | Open/completed goals (priority 0-3) |
| decision | list | Decisions made |
| note | list | Free-form notes |

## Bootstrap Packet

The `bootstrap()` method generates a context packet (default 4000 chars) in this order:
1. Identity + instructions + preferences (all)
2. Open goals by priority then recency
3. Last 5 decisions
4. Notes (if budget remains)

## MCP Tools

| Tool | Purpose |
|------|---------|
| `agent_list` | List available agents |
| `agent_use(name)` | Set active agent |
| `agent_show(name)` | Show bootstrap packet |
| `agent_bootstrap(name, max_chars)` | Get bootstrap packet |
| `agent_update(section, content, key, priority)` | Update agent state |
| `agent_done(key_or_query)` | Mark goal/decision done |
| `agent_search(query, name)` | Search agent memory |

## Schema v2 (binding)

Agent cartridges can bind to a model profile and tool allowlist via
`sqac agent bind`:

- `model_profile_id` — which model profile the agent runs under
- `secret_ref` / `secret_refs` — fail-closed allowlist of secret references
- `allowed_tools` — tool allowlist for the agent
- per-cartridge `sync_policy` — cloud-sync behavior

Schema-1 cartridges upgrade automatically on save.

## Cross-CLI Continuity

`mem_bootstrap` automatically prepends the active agent's packet. Set `SQAC_AGENT=0` to disable.

## Privacy

Agent state is plaintext in v1. Encryption can reuse vault crypto in a later release.
