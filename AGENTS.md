# ring-mcp Agent Context

FastMCP 3.4+ server for Ring doorbells, security cameras, and alarm systems.

## Quick Ref

```powershell
uv run ruff check src/
uv run pytest tests/ -q
uv run python -m ring_mcp    # MCP stdio
.\start.ps1                  # full stack
```

## Ports

| Port | Service |
|------|---------|
| 10728 | Webapp frontend (Vite) |
| 10729 | Webapp backend (FastAPI + MCP HTTP) |

## Key Files

| File | Purpose |
|------|---------|
| `ring_mcp/__init__.py` | FastMCP server entry, tool registration |
| `ring_mcp/http_server.py` | FastAPI HTTP server |
| `ring_mcp/tools/` | Individual tool modules |
| `web_sota/src/` | React SPA dashboard |
| `native/` | Tauri 2.0 desktop wrapper |


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
