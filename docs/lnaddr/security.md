---
title: Security
description: The threat model of deadhop lnaddr. What a compromised gateway, relay, admin key or node host can and cannot do, and how each is limited.
---

# Security

## What each part can do if it is taken

| Compromised | Can | Cannot |
| --- | --- | --- |
| **The gateway host** | serve its own invoices instead of yours (any LNURL-pay server can: wallets trust the server they fetch from); ask your node for invoices within the node's own limits; see payers' IP addresses and comments; ask whether an invoice your node made was paid, given its payment hash and address | spend anything; reach your node's network; change the node's backend, credential, allowed keys or relays; read your node's address |
| **A relay** | delay or drop messages (another relay still carries them); see that two keys exchange messages; resend a captured request within 5 minutes, which makes the node create one more unpaid invoice (within its rate limits) and sends the answer to the gateway, not to the relay | read them (NIP-44 encrypted, gift-wrapped); forge them (signed); store them (ephemeral events); resend one older than 5 minutes (the node checks the signed timestamp) |
| **An admin key** | change addresses and limits, and the node's relays and proxies, if remote settings are switched on; with proxies not locked, point the node at a proxy it controls (or test one) and so learn the node's IP address | change the backend, the credential or the allowed keys; drop every configured relay (the gateways' way in); change or test other proxies when `proxy_locked` is set; with remote settings off (the default), change anything or make the node connect through a proxy of its choosing |
| **A gateway admin key** (in the gateway's `admins`) | with remote settings on, change the gateway's relays and proxies; with proxies not locked, point the gateway at a proxy it controls and so see its traffic to relays (still encrypted) and its IP address | reach any node; change the nodes, domains or keys; leave a node without a relay in common with the gateway key; with remote settings off (the default), change anything or make the gateway connect through a proxy of its choosing |
| **The node's host** | everything the invoice credential allows: make and read invoices; read the invoice record, with payers' comments | spend, with an invoice-only credential |

Using an invoice-only credential matters most. See [Lightning backends](./backends.md) for each one.

## The node

The node has no listening socket. It makes only outbound websockets to relays and one HTTP connection to the backend.

The allowlist sits at the transport. Requests from keys not listed as gateways or admins are dropped before they are parsed. Admin tools also check the key, and gateway keys get `unauthorized`.

Gateways see three tools. The node has one key for gateways and admins, so its tool list is filtered by caller. A gateway is shown `list_addresses`, `make_invoice` and `verify_invoice` only, and is refused every other tool before it runs, including the network tools, which open connections from the node's machine. A test checks this over Nostr for every tool.

Network settings are for admins only. Relays and proxies change only through `update_network` and `reset_network`, from an admin key, while remote settings are on; `proxy_locked` keeps the proxies host-only. Changes are saved in `network.json` and recorded in `audit.jsonl`, both owner-only files in the data directory. The configured relays stay the way back. A remote relay list must keep one of them, and the node returns to them when saved ones stay unreachable. While admins cannot change the proxies (locked, or remote settings off), `check_proxy` tests only listed proxies and `resolve_i2p_name` is refused.

The node keeps its own bounds. Amounts, comment length, domains, the per-key and global rates and concurrency are the node's own, whatever the gateway sends. A request whose signed timestamp is more than 5 minutes off is refused.

Credentials stay put. The backend URL, credential and certificate pin are host-only settings. A remote change can only touch addresses and limits, relays and proxies, and only if remote settings were switched on.

Credentials in the clear stay local. Plain `http://` to the backend is accepted only for loopback, private addresses, container names, `.local`, `.internal` and overlay hosts, unless `insecure_http` says otherwise. LND and Core Lightning use self-signed certificates. Give the certificate file (or its SHA-256), and only that exact certificate is accepted.

Keys, saved settings, the invoice record and secret files must be owner-only. A secret file others can read is refused outright.

Verification tells a gateway little. `verify_invoice` answers only for an invoice the node made for that address (name and domain), given its payment hash. It says only whether the invoice was paid, and returns its preimage once paid (which the payer's wallet learns by paying) and the invoice. The comment, the amount and every other invoice stay with the admins (`list_invoices`, `lookup_invoice`). Hashes the node did not make never reach the backend, and the backend is asked about one invoice at most every 2 seconds and at most 30 times a minute in all.

## The gateway

Only LNURL paths are public. The public listener serves `/.well-known/lnurlp/…` (the pay parameters, the callback and the LUD-21 verify URL) and `/healthz`, nothing else. The admin interface has its own listener (loopback by default), and a test checks that every admin path is `404` in public.

Domains come from configuration. Callback URLs are built from configured domains, never from the request's `Host`. With several domains, the request's host picks one from the list. `X-Forwarded-Host` counts only from configured `trusted_proxies` or a Unix socket, and `X-Forwarded-For` only from configured `trusted_proxies`. On a Unix socket without them, all clients share one rate-limit budget.

Every invoice is checked before a wallet sees it, for amount, description hash, network, expiry and the optional pinned payee. Every verification is checked too. The invoice must be for the payment hash asked about, and a preimage must hash to it. Rate limits and connection limits are described in [hardening](./hardening.md).

The gateway's network is for its admins only. Its relays and proxies change only from a key in its `admins`, over a ContextVM server on its admin key. That server drops every other key before parsing, takes ephemeral gift wraps only, is never announced, and checks the key and the signed timestamp again in every tool. Changes need remote settings on and honour `proxy_locked` (also against saved proxies). They are saved in `network.json` and recorded in `audit.jsonl` (owner-only), and a change that cannot be recorded still gets its relay check and proxy probation. A relay or proxy change that would leave a node with no relay in common with the gateway key, or none it may use, is refused. A first proxy that does not work is undone back to straight connections. While admins cannot change the proxies, `check_proxy` tests only listed proxies and `resolve_i2p_name` is refused.

## The admin web interface

It is off unless `admin.listen` is set, and it refuses to share the public listener.

The sign-in token is in `admin.token` (owner-only). It is compared in constant time, with 5 attempts per minute per address.

Sessions are random 256-bit cookies, `HttpOnly`, `SameSite=Strict`, `Secure` unless on loopback, lasting 12 hours, at most 32 at once. A `Secure` session cookie is named `__Host-lnaddr_session`, so a browser refuses it from a subdomain or a plain-HTTP response.

Every form carries the session's CSRF token, and a request whose `Origin` is another site is refused. Pages are rendered on the server with no JavaScript, under `default-src 'none'` with `frame-ancestors 'none'`.

## Known limits

LNURL-pay trusts the HTTPS server. Whoever controls your domain's TLS or the gateway host can hand out other invoices. Pin your node's key on the gateway (`payee`) so the gateway at least refuses invoices your node did not sign.

Comments and payer IPs pass through the gateway, so run it somewhere you trust as much as your web server. Comments end up in the node's log (one escaped line per invoice) and in its invoice record (`invoices.jsonl`, owner-only, readable by admins over ContextVM), and nowhere else.

Anyone holding a `verify` URL can ask whether that invoice was paid. The URL holds a payment hash, which only the payer (and anyone they share the invoice with) knows.

A captured admin request can be replayed within the 5-minute window after the node's or the gateway's server was remade (a relay change, a proxy switch that moves the console, a restart). Each server instance drops events it has already seen, but a new instance starts with an empty list. The replay reaches only a listed admin key's tools, signed by that key, and repeats what that admin already asked for. This is accepted for both.

CI does not test against a live LND, Core Lightning, phoenixd or LNbits. The backend clients are tested against fakes that follow each API's documentation and sign real invoices.
