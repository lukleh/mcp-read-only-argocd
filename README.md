# MCP Read-Only Argo CD Server

[![Tests](https://github.com/lukleh/mcp-read-only-argocd/actions/workflows/test.yml/badge.svg)](https://github.com/lukleh/mcp-read-only-argocd/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

An MCP (Model Context Protocol) server that gives read-only access to one or more Argo CD
instances: applications with their resources and logs, projects, clusters and repositories. It only
sends GET requests.

It signs in with the `argocd.token` cookie of your browser session, so it works with SSO, needs no
API token, and has the same permissions as you have in the web UI.

## Quick start

You need [uv](https://github.com/astral-sh/uv).

1. Write a sample config to `~/.config/lukleh/mcp-read-only-argocd/connections.yaml`:

   ```bash
   uvx mcp-read-only-argocd@latest --write-sample-config
   ```

   `@latest` matters: without it, `uvx` can keep running an old cached release.

2. Edit the file. Its comments describe every setting and how to copy the cookie from the browser.
   It holds live credentials, so keep it private.

3. Add the server to your MCP client and restart the client:

   ```bash
   claude mcp add mcp-read-only-argocd --scope user -- uvx mcp-read-only-argocd@latest
   ```

   ```bash
   codex mcp add mcp-read-only-argocd -- uvx mcp-read-only-argocd@latest
   ```

`uvx mcp-read-only-argocd@latest --help` lists the other options. `MCP_READ_ONLY_ARGOCD_CONFIG_DIR`
and `MCP_READ_ONLY_ARGOCD_CACHE_DIR` change the directories as well.

## How the session is kept alive

- When Argo CD sends a new cookie, the server writes it back to `connections.yaml`.
- When Argo CD rejects the cookie (HTTP 401), the server tries once more with the cookie from
  Chrome on this computer (`Profile 1`, if it exists), and saves it if it works. If that fails too, sign in to
  Argo CD again and paste the new cookie.
- Edits to `connections.yaml` apply to the next tool call, without a restart.

## Development

```bash
uv sync --extra dev
uv run pytest -q
uv run python smoke_test.py  # calls every configured Argo CD instance
```

Releases are described in [RELEASING.md](RELEASING.md).

## License

MIT
