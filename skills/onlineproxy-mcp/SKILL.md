---
name: onlineproxy-mcp
description: >
  Install and keep OnlineProxy local MCP ready (CLI binary, HTTP server, API
  login) for mobile proxies. Use at session start when this skill is
  installed, and whenever the user mentions OnlineProxy, mobile proxies, proxy
  rotation, buying a proxy, or MCP proxy tools. Runs scripts/ensure-ready, asks
  for the API token in chat if missing, wires clients, and follows the buy /
  manage playbook. Never put the API token in MCP tool arguments.
---

# OnlineProxy MCP

Local Streamable HTTP MCP + CLI for [OnlineProxy](https://onlineproxy.io/) (mobile proxies).

**Site:** https://onlineproxy.io/  
**Top up:** https://onlineproxy.io/cabinet/v1/balance/top-up  
**Public install (no agent):** `curl -fsSL https://raw.githubusercontent.com/on-org/onlineproxy-mcp/main/install.sh | sh` (Windows: `irm …/install.ps1 | iex`)

## Persistence — run ensure first

At the **start of the session** (when this skill is available) and **before any** OnlineProxy / proxy / MCP work:

1. Resolve this skill directory (folder that contains this `SKILL.md`).
2. Run the ensure script with the shell tool:
   - macOS / Linux: `bash "<skill>/scripts/ensure-ready.sh"`
   - Windows: `pwsh -File "<skill>/scripts/ensure-ready.ps1"`
3. Read stdout `key=value` lines (`binary=`, `mcp=`, `auth=`, `endpoint=`, `action=`).

Do **not** skip this because the user did not say “install”.

### Act on status

| Status | Action |
|--------|--------|
| `action=ready` | Continue with the user task / playbook |
| `auth=missing` / `action=ask_api_key` | Ask the user to **paste their OnlineProxy API token** in chat (Account settings → API settings: https://onlineproxy.io/cabinet/v1/account). Then run `onlineproxy login --apikey '<token>'` (do not echo the token back, do not pass it to MCP tools). Re-run ensure. |
| `binary=fail` / `mcp=fail` | Show `error=` / `log=` once; fix PATH or retry install once |

Optional always-on (every Cursor chat): copy [`rules/onlineproxy-mcp.mdc`](rules/onlineproxy-mcp.mdc) into the project `.cursor/rules/` or paste into **Cursor → Settings → Rules → User Rules**.

## After ready

1. Confirm client wiring if tools are missing: `onlineproxy mcp install` (Cursor project default) or `--client cursor --global` / `vscode` / `claude` / `codex` / `all`.
2. Prefer the **MCP tools** when connected; CLI (`onlineproxy filters|tariffs|order|proxy …`) is fine as fallback.
3. Keep the server up (`ensure-ready` starts `onlineproxy mcp --no-tray` in the background). For a tray UI on a desktop: user can run `onlineproxy mcp` themselves or `onlineproxy mcp autostart install`.

## Security

- API token: local config (`onlineproxy login`) or `ONLINEPROXY_APIKEY` only.
- **Never** put the token in MCP tool arguments, commits, or repeated chat echoes.
- Non-loopback binds need `--allow-remote` (no auth on the MCP port — warn the user).

## Buy playbook (do not invent values)

1. `get_balance` (or `onlineproxy balance`) — if low, send the top-up link.
2. `list_proxy_filters` (optionally narrowed, e.g. `country: ["DE"]`) — countries, cities, operators, types, protocols on sale.
3. `list_proxy_tariffs` with the chosen filters — periods (days) and current prices.
4. Confirm period and price with the user, then `order_proxy` with the **same** filters, the period and its price exactly as listed (spends balance at once, no refund).
5. Give the user the `Connect` line (`protocol://login:password@host:port`).

## Manage playbook

- `list_proxies` (`expired: true` for finished ones) → `get_proxy(proxyId)` for credentials and settings.
- `rotate_proxy_ip` — new IP now, once per 120 s per proxy (a 429 says how long to wait).
- `rotate_proxy_city` — another server in the same city, once per 180 s; only proxies with city rotation.
- `update_proxy` — automatic IP rotation every N minutes (0–60, 0 = off) and/or city rotation every N hours (0, 2, 8, 12, 24).
- `list_fingerprint_profiles` / `set_proxy_fingerprint` — TCP fingerprint of private proxies (omit `profile` to reset).

Ids in `[brackets]` are `proxyId`s. Money is USD as decimal strings (`"2.50"`).

## Scripts in this skill

| Script | Role |
|--------|------|
| `scripts/ensure-ready.sh` / `.ps1` | Binary + MCP up + auth check |
| `scripts/install-binary.sh` / `.ps1` | Calls public `install.sh` / `install.ps1` (GitHub Releases) |
