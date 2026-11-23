# Installation

## From PyPI

```bash
pip install sqac                  # core: numpy + bundled Rust SIMD
pip install "sqac[mcp]"           # + MCP server for LLM integration
pip install "sqac[server]"        # + HTTP API server (FastAPI + uvicorn)
pip install "sqac[cloud]"         # + cloud sync (R2/S3/Supabase/MinIO/B2/Spaces)
pip install "sqac[vault]"         # + encrypted vault (cryptography, keyring, argon2-cffi)
pip install "sqac[all]"           # everything
```

## From Source

```bash
git clone https://github.com/sensesVoid/sqac.git && cd sqac
pip install -e ".[all]"
```

## Requirements

- Python >= 3.10 (3.10–3.13)
- numpy >= 1.24
- Rust (optional, for source builds — prebuilt wheels include SIMD)

Prebuilt wheels: Linux x86_64 + aarch64, Windows. macOS installs from the sdist (pure Python + optional Rust acceleration).

## Verifying Installation

```bash
sqac --version
# or
python -c "import sqac; print(sqac.__version__)"
```

## Optional Dependencies

| Extra | Packages | Purpose |
|-------|----------|---------|
| `mcp` | mcp>=2.0 | MCP server for LLM integration |
| `server` | fastapi, uvicorn | HTTP API server |
| `compress` | lz4 | Cartridge compression |
| `vault` | cryptography, keyring, argon2-cffi | Encrypted vault |
| `cloud` | boto3 | S3-compatible cloud sync |
| `all` | all of the above | Everything |