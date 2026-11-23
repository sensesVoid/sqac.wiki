# Vault

SQAC's vault cartridge stores secrets and PII as encrypted entries. Values are never returned by MCP tools — only via `vault exec` (env injection) or `vault_http` (host-allowlisted proxy).

## Quick Start

```bash
# Create a vault (keychain mode, default)
sqac vault init

# Named vaults (multi-vault registry)
sqac vault list-vaults
sqac vault use NAME

# Store a secret (reads from stdin on non-TTY)
echo "sk-..." | sqac vault put openai --type secret --label "OpenAI key" --allowed-host api.openai.com

# Or from an env var
sqac vault put openai --type secret --from-env OPENAI_API_KEY

# List entries (metadata only)
sqac vault list

# Use in a command
sqac vault exec --env OPENAI_API_KEY=vault:openai -- curl https://api.openai.com/v1/models

# Audit log
sqac vault audit --tail 20
```

## Portable Mode (for CI/shared machines)

```bash
sqac vault init --portable    # prompts for passphrase
sqac vault put key --type secret  # reads from stdin
```

## Security

- AES-256-GCM with random 96-bit nonce per entry
- DEK wrapped by OS keychain master key or Argon2id passphrase
- AAD binds entry to vault/name/type (tampering detected)
- No MCP tool returns plaintext values
- Audit log is hash-chained (tamper-evident) and contains no values
- Keychain-mode vaults are local-only (not syncable)

## PII Detection

```bash
sqac vault scan memory.sqac    # report PII in plaintext cartridges
```

Detects: email, phone, SSN, credit card (Luhn-validated), IP address, IBAN.

## MCP Tools

| Tool | Purpose |
|------|---------|
| `vault_list` | List entries (metadata only) |
| `vault_meta(name)` | Get entry metadata |
| `vault_http(name, method, url)` | Proxy HTTP request with secret |
| `vault_audit(limit)` | Read audit log |

**Deliberately absent:** `vault_get`, `vault_resolve`, `vault_put`, `vault_exec` — writes happen through CLI only.
