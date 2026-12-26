# MCP Read-Only Argo CD Server

[![Tests](https://github.com/lukleh/mcp-read-only-argocd/actions/workflows/test.yml/badge.svg)](https://github.com/lukleh/mcp-read-only-argocd/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

Lets an AI assistant such as Claude Code or Codex look at your Argo CD, without being able to change
anything. It is an MCP (Model Context Protocol) server for one or more Argo CD instances.

Ask, for example:

- "Which applications in production are out of sync or unhealthy?"
- "Show the logs of the failing pod in `my-app`."
- "Which resources does `my-app` manage, and what differs from Git?"

It can read applications with their resources, differences and logs, and also projects, clusters and
repositories. It only sends GET requests.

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
   It holds live credentials, so let only your user read it (`chmod 600`). When Argo CD rejects the
   cookie, the server looks for a newer one in Chrome on this computer.

3. Add the server to your MCP client and restart the client:

   ```bash
   claude mcp add mcp-read-only-argocd --scope user -- uvx mcp-read-only-argocd@latest
   ```

   ```bash
   codex mcp add mcp-read-only-argocd -- uvx mcp-read-only-argocd@latest
   ```

`uvx mcp-read-only-argocd@latest --help` lists the other options.

## Development

```bash
uv sync --extra dev
uv run pytest -q
```

`uv run python smoke_test.py` checks the connection and API access with your real config. It sends
read requests to every configured Argo CD instance, but it does not test the MCP tools.

Releases are described in [RELEASING.md](https://github.com/lukleh/mcp-read-only-argocd/blob/main/RELEASING.md).

## License

MIT
