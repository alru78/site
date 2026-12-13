---
title: Status pages
description: The deadhop relay web interface, with a public status page, an operator page on loopback, NIP-11 relay information and JSON counters.
---

# Status pages

The relay serves two small pages. Both are rendered on the server with no JavaScript, under a Content-Security-Policy that allows only the relay's own stylesheet and fonts. They refresh themselves every 15 seconds.

## The public status page

On the relay's main address, for a browser (`GET /`), the page shows the relay's name, description and public addresses. Below them come uptime, open connections, events relayed, deliveries, **dropped** (green at 0, red otherwise) and refused. The last hour is drawn as bars, with events accepted per minute above the line and refusals below it. One paragraph says what the relay carries.

It names no keys. Anyone can see how busy the relay is, but not whose traffic it carries.

![The public status page](/relay/status.png)

## The operator page

The operator page listens on `DEADHOP_RELAY_STATS_LISTEN` (`127.0.0.1:7448` by default) and has no sign-in, so keep it on loopback. It shows the same numbers and chart as the public page, and more.

The whitelist lists each key's label and npub, with a green dot while a connection is authenticated as it, and the requests in and events published for each key.

The traffic section counts events by writer (whitelisted keys, anyone, health checks), events held for a later subscriber and events in memory. It also counts connections turned away, on probation and closed, AUTH results, and bytes in and out.

Refusals are broken down by reason (`invalid`, `restricted`, `auth-required`, `rate-limited`, `pow`, `duplicate`, `blocked`). The last section lists every limit in effect.

![The operator page during a flood](/relay/operator.png)

When the relay is also served on Tor, I2P or FIPS, the operator page adds links between networks in its header, and a **Networks** row of cards. Each card shows open connections against the network's cap, the last hour as bars, and that hour's events and refusals. Each card opens the network's own page (`/networks/tor`, and so on) with only what arrived over it. The public page then lists every network's address, and no per-network numbers. See [Tor, I2P and FIPS](./networks.md#watching-each-network). With clearnet alone, neither page changes.

## For programs

| Path | Listener | What |
| --- | --- | --- |
| `/` with `Accept: application/nostr+json` | main | NIP-11: name, description, supported NIPs (1, 11, 13, 42, 59), limits, retention (kind 1059 is listed only in public mode) |
| `/stats.json` | main | The public numbers and the last hour |
| `/stats.json` | operator | Adds a `networks` list (per-network numbers and history) when the relay is served on more than clearnet |
| `/stats.json` | operator | Everything on the operator page |
| `/health` | both | `ok` |

`/stats.json` and NIP-11 allow any origin (CORS), so other pages can show them.
