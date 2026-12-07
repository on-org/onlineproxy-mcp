---
title: onlineproxy-mcp
description: Local MCP server (Streamable HTTP) and CLI for OnlineProxy — let an AI agent buy, manage and rotate mobile proxies.
---

`onlineproxy` is a single binary. `onlineproxy mcp` runs a local [MCP](https://modelcontextprotocol.io) server that
Cursor, Claude Code, VS Code Copilot, Codex and any other Streamable HTTP client can use. The same binary is a CLI
for the terminal and scripts.

```text
MCP client  ── Streamable HTTP ──►  onlineproxy mcp  ──►  OnlineProxy API
                                  http://127.0.0.1:8788/mcp
CLI: onlineproxy tariffs|order|proxy …  ──────────────────┘
                       local config or ONLINEPROXY_APIKEY
```

The API token stays on your machine (local config or `ONLINEPROXY_APIKEY`). Agents never see it and never pass it in
tool arguments.

## Quick start

1. Install the binary (macOS / Linux; Windows and other options in [Install](/install)):

   ```bash
   curl -fsSL https://raw.githubusercontent.com/on-org/onlineproxy-mcp/main/install.sh | sh
   ```

2. Create an API token in [Account settings → API settings](https://onlineproxy.io/cabinet/v1/account), save it and
   check it:

   ```bash
   onlineproxy login
   onlineproxy doctor
   ```

3. Start the server and keep it running (or enable [autostart](/configuration#autostart)):

   ```bash
   onlineproxy mcp
   # http://127.0.0.1:8788/mcp
   ```

4. Wire your client, e.g. Cursor for this project (others in [Connect a client](/clients)):

   ```bash
   onlineproxy mcp install
   ```

5. Ask the agent: *"Buy me a private mobile proxy in Germany for one day and give me the connect string."*

## What the agent can do

| | Tools | Money |
|---|---|---|
| Look | `get_balance`, `list_proxy_filters`, `list_proxy_tariffs` | free |
| Buy | `order_proxy` | charges the tariff price at once, no refund |
| Manage | `list_proxies`, `get_proxy`, `update_proxy`, `rotate_proxy_ip`, `rotate_proxy_city`, `list_fingerprint_profiles`, `set_proxy_fingerprint` | free |

All tools are described in [MCP tools](/tools).

## Pages

- [Install](/install) — install script per OS, agent skill, updates, uninstall.
- [Connect a client](/clients) — Cursor, Claude Code, VS Code, Codex, Claude Desktop, any HTTP client.
- [MCP tools](/tools) — every tool: inputs, answer, errors, and the agent flows.
- [CLI](/cli) — the same operations from the terminal, JSON output for scripts.
- [Configuration](/configuration) — API token, config file, environment, logs, autostart, tray, network safety.
- [Changelog](/changelog).
