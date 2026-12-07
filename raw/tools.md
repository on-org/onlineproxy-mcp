# MCP tools

> The 11 tools of onlineproxy mcp — inputs, answers, errors and the agent flows for buying and managing proxies.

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

<table>
<thead>
  <tr>
    <th>
      Tool
    </th>
    
    <th>
      Kind
    </th>
    
    <th>
      Spends
    </th>
  </tr>
</thead>

<tbody>
  <tr>
    <td>
      <a href="#get_balance">
        <code>
          get_balance
        </code>
      </a>
    </td>
    
    <td>
      account
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#list_proxy_filters">
        <code>
          list_proxy_filters
        </code>
      </a>
    </td>
    
    <td>
      catalog
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#list_proxy_tariffs">
        <code>
          list_proxy_tariffs
        </code>
      </a>
    </td>
    
    <td>
      catalog
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#order_proxy">
        <code>
          order_proxy
        </code>
      </a>
    </td>
    
    <td>
      buy
    </td>
    
    <td>
      charges the price at once
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#list_proxies">
        <code>
          list_proxies
        </code>
      </a>
    </td>
    
    <td>
      proxies
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#get_proxy">
        <code>
          get_proxy
        </code>
      </a>
    </td>
    
    <td>
      proxies
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#update_proxy">
        <code>
          update_proxy
        </code>
      </a>
    </td>
    
    <td>
      proxies
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#rotate_proxy_ip">
        <code>
          rotate_proxy_ip
        </code>
      </a>
    </td>
    
    <td>
      proxies
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#rotate_proxy_city">
        <code>
          rotate_proxy_city
        </code>
      </a>
    </td>
    
    <td>
      proxies
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#list_fingerprint_profiles">
        <code>
          list_fingerprint_profiles
        </code>
      </a>
    </td>
    
    <td>
      proxies
    </td>
    
    <td>
      —
    </td>
  </tr>
  
  <tr>
    <td>
      <a href="#set_proxy_fingerprint">
        <code>
          set_proxy_fingerprint
        </code>
      </a>
    </td>
    
    <td>
      proxies
    </td>
    
    <td>
      —
    </td>
  </tr>
</tbody>
</table>

Nothing is cached: every call goes to the API, so `list_proxy_tariffs` always shows the price `order_proxy` accepts.

## Filters

`list_proxy_filters`, `list_proxy_tariffs` and `order_proxy` take the same optional filters; each is a list, omitted
or empty = any:

<table>
<thead>
  <tr>
    <th>
      Argument
    </th>
    
    <th>
      Values
    </th>
  </tr>
</thead>

<tbody>
  <tr>
    <td>
      <code>
        country
      </code>
    </td>
    
    <td>
      ISO 3166-1 alpha-2, e.g. <code>
        ["DE"]
      </code>
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        region
      </code>
    </td>
    
    <td>
      region names from <code>
        list_proxy_filters
      </code>
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        city
      </code>
    </td>
    
    <td>
      city names from <code>
        list_proxy_filters
      </code>
      
       (without the country in brackets)
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        operator
      </code>
    </td>
    
    <td>
      operator names from <code>
        list_proxy_filters
      </code>
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        type
      </code>
    </td>
    
    <td>
      <code>
        private
      </code>
      
       (one user per proxy), <code>
        shared
      </code>
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        protocol
      </code>
    </td>
    
    <td>
      <code>
        http
      </code>
      
      , <code>
        socks5
      </code>
    </td>
  </tr>
</tbody>
</table>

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

<table>
<thead>
  <tr>
    <th>
      Argument
    </th>
    
    <th>
      Required
    </th>
    
    <th>
      
    </th>
  </tr>
</thead>

<tbody>
  <tr>
    <td>
      <a href="#filters">
        filters
      </a>
    </td>
    
    <td>
      no
    </td>
    
    <td>
      the same as for <code>
        list_proxy_tariffs
      </code>
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        cityRotation
      </code>
    </td>
    
    <td>
      no
    </td>
    
    <td>
      <code>
        true
      </code>
      
       — only proxies with server rotation within the city
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        period
      </code>
    </td>
    
    <td>
      yes
    </td>
    
    <td>
      days, one of <code>
        list_proxy_tariffs
      </code>
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        price
      </code>
    </td>
    
    <td>
      yes
    </td>
    
    <td>
      that period's price unchanged, e.g. <code>
        "2.50"
      </code>
    </td>
  </tr>
</tbody>
</table>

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

<table>
<thead>
  <tr>
    <th>
      Argument
    </th>
    
    <th>
      
    </th>
  </tr>
</thead>

<tbody>
  <tr>
    <td>
      <code>
        rotateIpFreq
      </code>
    </td>
    
    <td>
      automatic IP rotation every N minutes, 0–60; <code>
        0
      </code>
      
       off
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        rotateCityFreq
      </code>
    </td>
    
    <td>
      automatic city rotation every N hours: <code>
        0
      </code>
      
      , <code>
        2
      </code>
      
      , <code>
        8
      </code>
      
      , <code>
        12
      </code>
      
      , <code>
        24
      </code>
      
      ; only proxies with city rotation
    </td>
  </tr>
</tbody>
</table>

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

<table>
<thead>
  <tr>
    <th>
      Code
    </th>
    
    <th>
      HTTP
    </th>
    
    <th>
      Meaning / next step
    </th>
  </tr>
</thead>

<tbody>
  <tr>
    <td>
      <code>
        AUTH
      </code>
    </td>
    
    <td>
      401, 403
    </td>
    
    <td>
      Token missing or wrong, API access off, or this IP not allowed — check API settings, <code>
        onlineproxy login
      </code>
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        BANNED
      </code>
    </td>
    
    <td>
      456
    </td>
    
    <td>
      The account is banned
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        NOT_FOUND
      </code>
    </td>
    
    <td>
      404
    </td>
    
    <td>
      No such proxy — <code>
        list_proxies
      </code>
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        VALIDATION
      </code>
    </td>
    
    <td>
      422
    </td>
    
    <td>
      The fields listed are invalid
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        RATE_LIMIT
      </code>
    </td>
    
    <td>
      429
    </td>
    
    <td>
      Too many calls or a rotation cooldown — wait the seconds given
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        REFUSED
      </code>
    </td>
    
    <td>
      400
    </td>
    
    <td>
      The API refused (no stock, wrong price, low balance, expired proxy, unsupported feature)
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        API_ERROR
      </code>
    </td>
    
    <td>
      other
    </td>
    
    <td>
      Temporary server error — retry once
    </td>
  </tr>
</tbody>
</table>
