---
title: MCP tools
description: The 11 tools of onlineproxy mcp — inputs, answers, errors and the agent flows for buying and managing proxies.
navigation:
  order: 3
---

Every tool answers with plain text written for the agent: the data, the ids in `[brackets]` and what to do next.
A failed call is an MCP tool error (`isError: true`) whose text gives the API message, the field errors and the next
step; it is not a protocol error. Arguments are camelCase JSON.

Ids in `[brackets]` are proxy ids (`proxyId`). Never invent them — take them from `order_proxy` or `list_proxies`.
Money is USD as decimal strings (`"2.50"`).

## Agent flows

Buy:

```text
get_balance
→ list_proxy_filters(country?, city?, …)        values on sale
→ list_proxy_tariffs(same filters)              periods and prices
→ confirm period and price with the user
→ order_proxy(same filters, period, price)      charges the balance
→ give the user the Connect line
```

Manage:

```text
list_proxies → get_proxy(proxyId)
→ rotate_proxy_ip(proxyId)                      once per 120 s
→ update_proxy(proxyId, rotateIpFreq?, rotateCityFreq?)
```

| Tool | Kind | Spends |
|---|---|---|
| [`get_balance`](#get_balance) | account | — |
| [`list_proxy_filters`](#list_proxy_filters) | catalog | — |
| [`list_proxy_tariffs`](#list_proxy_tariffs) | catalog | — |
| [`order_proxy`](#order_proxy) | buy | charges the price at once |
| [`list_proxies`](#list_proxies) | proxies | — |
| [`get_proxy`](#get_proxy) | proxies | — |
| [`update_proxy`](#update_proxy) | proxies | — |
| [`rotate_proxy_ip`](#rotate_proxy_ip) | proxies | — |
| [`rotate_proxy_city`](#rotate_proxy_city) | proxies | — |
| [`list_fingerprint_profiles`](#list_fingerprint_profiles) | proxies | — |
| [`set_proxy_fingerprint`](#set_proxy_fingerprint) | proxies | — |

Nothing is cached: every call goes to the API, so `list_proxy_tariffs` always shows the price `order_proxy` accepts.

## Filters

`list_proxy_filters`, `list_proxy_tariffs` and `order_proxy` take the same optional filters; each is a list, omitted
or empty = any:

| Argument | Values |
|---|---|
| `country` | ISO 3166-1 alpha-2, e.g. `["DE"]` |
| `region` | region names from `list_proxy_filters` |
| `city` | city names from `list_proxy_filters` (without the country in brackets) |
| `operator` | operator names from `list_proxy_filters` |
| `type` | `private` (one user per proxy), `shared` |
| `protocol` | `http`, `socks5` |

## get_balance

The account balance in USD. No arguments.

```text
Balance: $97.50 USD

Catalog tools are free. order_proxy charges the tariff price at once (no refund).
Top up: https://onlineproxy.io/cabinet/v1/balance/top-up
```

## list_proxy_filters

The values proxies on sale have, narrowed by the [filters](#filters) passed.

```text
Proxies on sale for filter: any
country: DE, US
region: Land Berlin, New York
city: Berlin (DE), New York (US)
operator: Vodafone (DE), Verizon (US)
type: private, shared
protocol: http, socks5
```

## list_proxy_tariffs

Rental periods (days) with the current minimum price for the [filters](#filters). Empty when nothing matches.

```text
Tariffs for filter: country=DE
- period 1 day(s): price $2.50
- period 7 day(s): price $12.00
- period 30 day(s): price $40.00
```

## order_proxy

Buys one proxy. **Spends balance**: the price is charged at once and not refunded. The tool is marked not read-only and
not idempotent, so clients ask before running it; the agent is told to confirm period and price with the user.

| Argument | Required | |
|---|---|---|
| [filters](#filters) | no | the same as for `list_proxy_tariffs` |
| `cityRotation` | no | `true` — only proxies with server rotation within the city |
| `period` | yes | days, one of `list_proxy_tariffs` |
| `price` | yes | that period's price unchanged, e.g. `"2.50"` |

Answers with the proxy: id, `Connect: protocol://login:password@host:port`, location, type, validity, rotation
settings and the rotation link. Refusals (HTTP 400: nothing matches, the price is not the current one, low balance)
charge nothing and say to re-read `list_proxy_tariffs` / `get_balance`.

## list_proxies

Active proxies, or finished ones with `expired: true`: id, host:port, protocol, location, type and end date. No
credentials — `get_proxy` shows them.

## get_proxy

One proxy (`proxyId`) with credentials, validity, IP and city rotation settings and the rotation link (secret: anyone
with it can change the IP).

## update_proxy

`proxyId` plus at least one of:

| Argument | |
|---|---|
| `rotateIpFreq` | automatic IP rotation every N minutes, 0–60; `0` off |
| `rotateCityFreq` | automatic city rotation every N hours: `0`, `2`, `8`, `12`, `24`; only proxies with city rotation |

Answers with the updated proxy. Invalid values come back as a validation error listing the field.

## rotate_proxy_ip

A new IP for `proxyId` now, by the proxy's rotation link. Queued: the IP changes within seconds and open connections
may drop. Once per 120 s per proxy; earlier calls answer a rate-limit error with the seconds to wait. Proxies without
a rotation link cannot rotate on demand (the answer says so).

## rotate_proxy_city

Moves `proxyId` to another server in the same city. Only proxies with city rotation; once per 180 s per proxy.

## list_fingerprint_profiles

The TCP-fingerprint profiles a private proxy (`proxyId`) can use and the current one.

## set_proxy_fingerprint

Sets `profile` (one of `list_fingerprint_profiles`) on `proxyId`; omit `profile` to reset to the provider default.

## Errors

| Code | HTTP | Meaning / next step |
|---|---|---|
| `AUTH` | 401, 403 | Token missing or wrong, API access off, or this IP not allowed — check API settings, `onlineproxy login` |
| `BANNED` | 456 | The account is banned |
| `NOT_FOUND` | 404 | No such proxy — `list_proxies` |
| `VALIDATION` | 422 | The fields listed are invalid |
| `RATE_LIMIT` | 429 | Too many calls or a rotation cooldown — wait the seconds given |
| `REFUSED` | 400 | The API refused (no stock, wrong price, low balance, expired proxy, unsupported feature) |
| `API_ERROR` | other | Temporary server error — retry once |
