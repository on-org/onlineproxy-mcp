---
title: CLI
description: The MCP tools from the terminal — onlineproxy balance, tariffs, order, proxy — with a stable JSON envelope for scripts.
navigation:
  order: 4
---

The CLI runs the same operations as the [MCP tools](/tools) and prints the same text. Every command has `--help`.

## Account

```bash
onlineproxy login                   # save the API token (prompted, hidden)
onlineproxy login --apikey TOKEN    # non-interactive
onlineproxy logout                  # remove the stored token
onlineproxy doctor                  # config, token, API reachability, endpoint
onlineproxy balance
```

`login` checks the token with the balance request. A token the API rejects (401 / 403) is not saved; on a network
error the token is saved with a warning.

## Buy

Filters repeat: `--country DE --country US`; omitted = any. `--type private|shared`, `--protocol http|socks5`,
`--region`, `--city`, `--operator`.

```bash
onlineproxy filters                         # values on sale
onlineproxy filters --country DE
onlineproxy tariffs --country DE --type private
onlineproxy order --country DE --type private --period 1 --price 2.50   # charges at once
onlineproxy order --country DE --city-rotation --period 7 --price 12.00
```

## Proxies

```bash
onlineproxy proxy list                      # active; --expired for finished ones
onlineproxy proxy show 1001                 # credentials and settings
onlineproxy proxy update 1001 --rotate-ip-freq 10 --rotate-city-freq 0
onlineproxy proxy rotate 1001               # new IP (once per 120 s)
onlineproxy proxy rotate-city 1001          # another server in the city (once per 180 s)
onlineproxy proxy fingerprints 1001
onlineproxy proxy set-fingerprint 1001 windows
onlineproxy proxy set-fingerprint 1001      # reset to the provider default
```

## Server and clients

```bash
onlineproxy mcp                           # start the MCP server (tray where available)
onlineproxy mcp --bind 127.0.0.1:9000
onlineproxy mcp --no-tray
onlineproxy mcp install [--client cursor|vscode|claude|codex|all] [--project|--global]
onlineproxy mcp autostart install|status|start|uninstall
```

See [Connect a client](/clients) and [Configuration](/configuration).

## Settings

```bash
onlineproxy config show                   # path, base URL, language, token status (never the token)
onlineproxy config path
onlineproxy config set --lang ru
onlineproxy config set --base-url https://onlineproxy.io/api/
```

## JSON output

`--format json` prints one envelope on stdout, for scripts and integrations:

```bash
onlineproxy --format json tariffs --country DE
```

```json
{
  "ok": true,
  "command": "tariffs",
  "data": {
    "filter": "country=DE",
    "tariffs": [
      { "period": 1, "price": "2.50" },
      { "period": 7, "price": "12.00" },
      { "period": 30, "price": "40.00" }
    ]
  }
}
```

On failure `ok` is `false` and the exit code is non-zero:

```json
{
  "ok": false,
  "command": "order",
  "error": {
    "code": "REFUSED",
    "message": "OnlineProxy API: No proxies available to order (HTTP 400).\nNothing was bought and nothing charged. …"
  }
}
```

`command` is `balance`, `filters`, `tariffs`, `order`, `proxy.list`, `proxy.show`, `proxy.update`, `proxy.rotate`,
`proxy.rotate-city`, `proxy.fingerprints`, `proxy.set-fingerprint`, `login`, `doctor`, `config.show`, ….
Error codes: see [MCP tools → Errors](/tools#errors).

## Global flags

| Flag | Meaning |
|---|---|
| `--format text\|json` | Human text (default) or the JSON envelope. |
| `--color auto\|always\|never` | Colors in text output. |
| `-v`, `--verbose` | Debug logs on stderr (ignored when `RUST_LOG` is set). |
| `--no-update-check` | Skip the daily GitHub release check. |
