# Cartridge Types

SQAC supports three cartridge types, distinguished by the `cartridge_type` field in the header.

## Memory (default)

The standard cartridge type. Stores facts, skills, and documentation as plaintext.

- **Header version**: v4
- **Entries**: plaintext payload with packed key bits
- **Search**: included in default search and rack
- **Use cases**: facts, skills, reference docs, conversation turns

## Agent

Persona + working state cartridge.

- **Header version**: v4 (old readers see a normal memory cartridge)
- **Entries**: typed sections (identity, instruction, preference, goal, decision, note)
- **Search**: excluded from default search (type-based isolation)
- **Use cases**: agent personas, working memory, task tracking

### Sections

| Section | Type | Semantics |
|---------|------|-----------|
| identity | singleton | Who the agent is |
| instruction | singleton | How the agent should behave |
| preference | singleton | User preferences |
| goal | list | Open/completed goals (priority 0-3) |
| decision | list | Decisions made (last 5 in bootstrap) |
| note | list | Free-form notes (if budget remains) |

## Vault

Encrypted secret/PII storage.

- **Header version**: v5 (old readers refuse before parsing entries)
- **Entries**: AES-256-GCM ciphertext with plaintext metadata
- **Search**: excluded from default search (type-based isolation)
- **Use cases**: API keys, passwords, PII, tokens

### Modes

| Mode | Key storage | Portability |
|------|------------|-------------|
| Keychain (default) | OS keychain | Local machine only |
| Portable (`--portable`) | Argon2id passphrase | Syncable as ciphertext |

### Reference Syntax

```
vault:NAME          # canonical
${vault:NAME}       # braced
vault://NAME        # URL-style
```
