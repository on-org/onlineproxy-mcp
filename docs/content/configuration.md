---
title: Configuration
description: API token, config file and environment, logs, autostart, the system tray and network safety of onlineproxy mcp.
navigation:
  order: 5
---

## API token

Create the token in [Account settings → API settings](https://onlineproxy.io/cabinet/v1/account) (API access must be
on; if you set an IP allowlist, add this machine's IP). The server and the CLI read it from,
in this order:

1. `ONLINEPROXY_APIKEY` (environment);
2. the config file written by `onlineproxy login`.

It is sent to the API as `Authorization: Bearer <token>`, never in a URL, and never appears in tool arguments, answers
or logs. A running server re-reads the config on each tool call, so `onlineproxy login` / `logout` take effect without a
restart.

## Config file

`onlineproxy config path` prints it: `~/.config/onlineproxy/config.json` on Linux,
`~/Library/Application Support/io.onlineproxy.onlineproxy/config.json` on macOS,
`%APPDATA%\onlineproxy\onlineproxy\config\config.json` on Windows.

```json
{
  "apikey": "…",
  "base_url": "https://onlineproxy.io/api/",
  "lang": "en"
}
```

| Field | Default | Set with |
|---|---|---|
| `apikey` | — | `onlineproxy login` / `onlineproxy logout` |
| `base_url` | `https://onlineproxy.io/api/` | `onlineproxy config set --base-url …` |
| `lang` | `en` | `onlineproxy config set --lang ru` (language of API texts) |

## Environment

| Variable | Meaning |
|---|---|
| `ONLINEPROXY_APIKEY` | API token; overrides the config file. |
| `ONLINEPROXY_NO_UPDATE` | `1` turns off the daily release check. |
| `RUST_LOG` | Log filter, e.g. `onlineproxy_mcp=debug` (wins over `-v`). |

## Logs

`onlineproxy mcp` logs to stderr at `info`: start-up (bind address, where the token comes from — never the token), and each
tool call with its duration and result (never credentials or rotation links).

```bash
onlineproxy mcp                                  # onlineproxy_mcp=info
onlineproxy -v mcp                               # onlineproxy_mcp=debug
RUST_LOG=onlineproxy_mcp=debug onlineproxy mcp     # explicit filter
```

## Autostart

Start the server at login / reboot, the same way on every OS:

| OS | User (default) | `--system` |
|---|---|---|
| Windows | HKCU Run | HKLM Run (admin) |
| macOS | LaunchAgent in `~/Library/LaunchAgents` | LaunchDaemon (sudo) |
| Linux | systemd `--user` | systemd system unit (sudo) |

```bash
onlineproxy mcp autostart install               # enable + start in the background
onlineproxy mcp autostart install --bind 127.0.0.1:8788
onlineproxy mcp autostart status
onlineproxy mcp autostart start                 # start now, autostart unchanged
onlineproxy mcp autostart uninstall
sudo onlineproxy mcp autostart install --system
```

The user level runs as you, so `onlineproxy login` and the config keep working.

## System tray

While `onlineproxy mcp` runs, a tray icon shows the balance and the active proxies, and lets you:

- copy a proxy's connect URL (`protocol://login:password@host:port`) or `host:port`;
- rotate a proxy's IP;
- install the Cursor / VS Code client config;
- toggle **Start at login**;
- **Quit MCP**.

`--no-tray` runs headless (SSH, CI). On Linux the tray needs a desktop session (`DISPLAY` / `WAYLAND_DISPLAY`) and the
GTK / AppIndicator libraries (`libgtk-3`, `libayatana-appindicator3`); the Linux release binaries are headless.

## Network safety

The MCP endpoint has **no authentication**: anyone who can reach it can spend your balance. It binds to
`127.0.0.1:8788` and refuses other addresses unless you pass `--allow-remote`:

```bash
onlineproxy mcp --bind 0.0.0.0:8788 --allow-remote
```

Do that only behind your own HTTPS and access control (a reverse proxy with auth, a VPN). Requests with a `Host` header
other than the bind address and loopback are rejected.
