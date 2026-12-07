[![GitHub release](https://img.shields.io/github/v/release/on-org/onlineproxy-mcp?style=for-the-badge&label=release)](https://github.com/on-org/onlineproxy-mcp/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/on-org/onlineproxy-mcp/total?style=for-the-badge)](https://github.com/on-org/onlineproxy-mcp/releases)
[![Rust](https://img.shields.io/badge/rust-1.89%2B-orange?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0d9488?style=for-the-badge)](https://modelcontextprotocol.io)
[![GitHub issues](https://img.shields.io/github/issues/on-org/onlineproxy-mcp?style=for-the-badge)](https://github.com/on-org/onlineproxy-mcp/issues)
[![GitHub stars](https://img.shields.io/github/stars/on-org/onlineproxy-mcp?style=for-the-badge)](https://github.com/on-org/onlineproxy-mcp/stargazers)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue?style=for-the-badge)](LICENSE)

![OnlineProxy MCP](assets/hero.png)

# OnlineProxy MCP

Local [MCP](https://modelcontextprotocol.io) server (Streamable HTTP) and CLI for [OnlineProxy](https://onlineproxy.io): buy, manage and rotate mobile proxies.

**Documentation: https://on-org.github.io/onlineproxy-mcp/**

The API token lives in local config (`onlineproxy login`) or `ONLINEPROXY_APIKEY`. Never pass the token in tool arguments.

## Install

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/on-org/onlineproxy-mcp/main/install.sh | sh

# Windows PowerShell
irm https://raw.githubusercontent.com/on-org/onlineproxy-mcp/main/install.ps1 | iex

# or let your agent install it (agent skill)
npx skills add on-org/onlineproxy-mcp
```

Binaries: [GitHub Releases](https://github.com/on-org/onlineproxy-mcp/releases). Details: [Install](https://on-org.github.io/onlineproxy-mcp/install).

## Quick start

```bash
onlineproxy login          # paste the API token
onlineproxy mcp            # http://127.0.0.1:8788/mcp — keep it running
onlineproxy mcp install    # wire Cursor for this project (other clients: see the docs)
```

Then ask the agent: *"Buy me a private mobile proxy in Germany for one day and give me the connect string."*

## Documentation

- [Install](https://on-org.github.io/onlineproxy-mcp/install) — per OS, agent skill, updates
- [Connect a client](https://on-org.github.io/onlineproxy-mcp/clients) — Cursor, Claude Code, VS Code, Codex, Claude Desktop
- [MCP tools](https://on-org.github.io/onlineproxy-mcp/tools) — all 11 tools with inputs, answers and errors
- [CLI](https://on-org.github.io/onlineproxy-mcp/cli) — terminal commands, JSON output
- [Configuration](https://on-org.github.io/onlineproxy-mcp/configuration) — key, env, logs, autostart, tray, network safety
- [Changelog](https://on-org.github.io/onlineproxy-mcp/changelog)

## License

Apache License 2.0. Ported from [onlinesim-mcp](https://github.com/on-org/onlinesim-mcp) (same architecture), built on [onlineproxy-rs-api](https://crates.io/crates/onlineproxy-rs-api).
