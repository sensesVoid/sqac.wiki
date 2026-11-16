# CLI Reference

## Memory

```bash
sqac teach "content" [--key KEY] [--kind fact|skill|doc|turn] [--db PATH]
sqac search "query" [--k N] [--kind KIND] [--threshold FLOAT] [--db PATH]
sqac pack INPUT -o OUTPUT [--kind KIND] [--name NAME]
sqac stats [--db PATH]
sqac compact [--db PATH]
```

## Vault

```bash
sqac vault init [--portable]
sqac vault put NAME --type secret|pii [--label TEXT] [--allowed-host HOST]... [--from-env VAR | --from-file PATH]
sqac vault list [--json]
sqac vault rm NAME
sqac vault exec --env VAR=vault:NAME [--env ...] [--no-redact] -- CMD [ARGS...]
sqac vault audit [--tail N]
sqac vault scan [CARTRIDGE...]
sqac vault import-env .env [--prefix]
sqac vault rotate [--portable|--keychain]
```

## Agent

```bash
sqac agent init NAME [--role ROLE]
sqac agent list
sqac agent use NAME
sqac agent show [NAME]
sqac agent set SECTION CONTENT [--key KEY] [--priority N] [--name NAME]
sqac agent note CONTENT [--name NAME]
sqac agent done KEY_OR_QUERY [--name NAME]
sqac agent bootstrap [--max-chars N] [--name NAME]
sqac agent search QUERY [--name NAME]
```

## Code Graph

```bash
sqac graph init [ROOT]
sqac graph explore SYMBOL [--root ROOT]
sqac graph blast SYMBOL [--depth N] [--root ROOT]
sqac graph callers SYMBOL [--root ROOT]
sqac graph callees SYMBOL [--root ROOT]
sqac graph search QUERY [--kind KIND] [--top N] [--root ROOT]
sqac graph stats [--root ROOT]
sqac graph watch [ROOT] [--interval SECONDS]
```

## Server & Visualization

```bash
sqac serve --dir DIR [--port PORT] [--host HOST] [--api-key KEY] [--rack] [--session BUCKET]
sqac viz [--dir DIR] [--port PORT]
```

## Project

```bash
sqac init [ROOT] [-o DIR] [--semantic] [--exclude PATTERN]
sqac track [ROOT] [--interval SECONDS]
sqac mcp setup [--dir DIR] [--host HOST] [--hook-project PATH]
```
