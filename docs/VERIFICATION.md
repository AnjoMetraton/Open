# Verificação

- `bun build plugins/provider-block-masking/index.ts --external @opencode/plugin`
- `bun build plugins/user-system-role/index.ts --external @opencode/plugin`
- `bun build plugins/background-memory/index.ts --external @opencode/plugin`
- `bun build plugins/voice-output/index.ts --external @opencode/plugin`
- `bun build plugins/finish-reason-guard/index.ts --external @opencode/plugin`
- `bun build plugins/stream-auto-continue/index.ts --external @opencode/plugin`
- `python -m py_compile mcp-servers/artex/scopesentry_mcp.py mcp-servers/artex/ghidra_mcp.py`
- JSON checks
- ZIP checks
- Checksum checks
- Scan checks
- Fresh repository check `git rev-list --count HEAD = 1`
