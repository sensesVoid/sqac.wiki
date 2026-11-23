# CLI Reference

## Memory

```bash
sqac teach "content" [--key KEY] [--kind fact|skill|doc|turn|task] [--source SRC] [--db PATH]
sqac search "query" [--k N] [--kind KIND] [--threshold FLOAT] [--db PATH]
sqac get <mem_id>                    # O(1) exact lookup by mem_id (v1.4.0)
sqac pack INPUT -o OUTPUT [--kind KIND] [--name NAME] [--source SRC] [--db PATH]
sqac stats [--db PATH]
sqac compact [--db PATH]
sqac export CARTRIDGE [--format md|json]   # plaintext cartridges only
sqac diff OLD.sqac NEW.sqac [--format md|json]
sqac checkpoint create|recover|stats       # rate-limit recovery checkpoints
```

## Project

```bash
sqac init [ROOT] [-o DIR] [--semantic] [--exclude PATTERN] [--no-gitignore]
sqac track [ROOT] [--interval SECONDS] [--watch] [--rack DIR] [--rack-name NAME]
sqac mcp setup [--dir DIR] [--host HOST] [--hook-project PATH]
```

## Vault

```bash
sqac vault init [--portable]
sqac vault list-vaults
sqac vault use NAME
sqac vault put NAME --type secret|pii [--label TEXT] [--allowed-host HOST]... [--from-env VAR | --from-file PATH]
sqac vault list [--json]
sqac vault rm NAME
sqac vault exec --env VAR=vault:NAME [--env ...] [--no-redact] -- CMD [ARGS...]
sqac vault audit [--tail N]
sqac vault scan [CARTRIDGE...]
sqac vault set-policy ...
sqac vault import-env .env [--prefix]
sqac vault rotate [--portable|--keychain]
```

## Secret Domain (references only, never values)

```bash
sqac secret init
sqac secret list
sqac secret put-ref ...
sqac secret get-meta ...
sqac secret rm ...
sqac secret rename ...
sqac secret list-domains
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
sqac agent bind ...            # schema-v2 binding fields
```

## Cloud

```bash
sqac cloud init [--provider r2|s3|supabase|minio|b2|spaces] [--bucket NAME]
sqac cloud status [--show-denied]
sqac cloud sync [push|pull|both]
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
sqac serve --dir DIR [--port PORT] [--host HOST] [--api-key KEY] [--rack] [--session BUCKET] [--readonly] [--scope STEMS]
sqac dashboard [--dir DIR] [--port PORT] [--host HOST] [--api-key KEY] [--rack] [--no-browser]
sqac viz [--dir DIR] [--port PORT] [--threshold FLOAT] [--no-browser]
```

## Diagnostics

```bash
sqac report "title" -d "description"    # file a GitHub issue with diagnostics
```