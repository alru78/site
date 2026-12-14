---
title: Hardening
description: What deadhop lnaddr does so invoices keep flowing through relay outages, node restarts, slow backends, floods and bad replies.
---

# Hardening

The rule is that **as long as one relay works and the node is up, invoices flow.** Everything else fails fast and clearly, then recovers by itself.

## Relays

Every event goes to every configured relay, and the first relay to accept it wins. A relay that hangs or refuses is skipped; nothing waits for it.

Relays reconnect by themselves. A test takes the only relay away and brings it back on the same address. While it is gone invoices fail with `503`, and once it is back they resume with neither service restarted. The gateway and node can each list their own relays; they only need one in common.

The node's relays run on the network engine. Proxies are probed every minute against the relays they carry, a proxy switch moves only the relays whose route changed, and every relay is checked end to end every 5 minutes. New relays that do not connect within 30 seconds are undone, and saved relays with nothing connected for 10 minutes (or none at start) give way to the configured ones. See [node configuration](./node.md#relays-and-proxies). The gateway's relays run on the same engine, a lane per key. A proxy switch moves each node pool in place when its relays stay the same (see [gateway configuration](./gateway.md#relays-and-proxies)).

Encrypted messages are **ephemeral gift wraps** (kind 21059). Relays forward them and store nothing, so a stored reply can never be replayed to a later request. Tests found this. With persistent gift wraps (kind 1059) a restarted client could receive an old reply.

## Node restarts

Calls are stateless, so there is no session to lose. The first invoice after a node restart works without restarting the gateway.

While the node is down, lookups are still answered from the gateway's cache, and invoices fail within the deadline with a clear LNURL error (`503`). A gateway that has never reached its node also answers `503`, rather than "no such address".

A call that times out is retried once if the deadline allows. Each call is a fresh request, so at worst the backend makes one extra unpaid invoice that expires. A client whose relay connection died is rebuilt on the next call.

## Backends

Every backend call has a timeout (10 s by default) and a bound on calls in flight. Beyond it, callers get `busy` after half a timeout instead of queuing forever.

Backend errors are logged on the node in one printable line of at most 200 characters. The gateway and the wallet only learn that the node did not make an invoice.

Every invoice is checked twice, by the node and again by the gateway. Both check the amount, the description hash, the network, that at least 30 s are left before expiry, and (if pinned) the signing key. If the description changed on the node since the gateway's last refresh, the gateway refreshes once and checks again before refusing.

## Floods and abuse

The gateway rate-limits by client address, per minute. Invoices, lookups and verifications each have their own budget. Lookups get four times as much, since they are cached, and so do verifications, since wallets poll them.

A verification polled many times costs the backend at most one lookup every 2 seconds per invoice, and the node makes at most 30 a minute in all. It costs none once the invoice is paid or long expired, and none for a payment hash the node did not make. So polling wallets cannot use up a Core Lightning rune's `rate` that invoices need.

The node's invoice record is bounded. Unpaid invoices go an hour after they expired, and at most 100,000 are kept. The node also rate-limits by calling key, globally and per key, whatever the gateway does.

The gateway holds at most `max_connections` open connections. A client that sends nothing, or idles on a kept-alive connection, is dropped after 10 s, so it cannot hold a slot. This was tested with one slot, where a silent socket and an idle keep-alive client both gave way.

Unknown names, bad amounts and long comments are refused before anything is sent to the node.

## Process

Each service stops cleanly on SIGINT or SIGTERM. The handlers are installed at start, so a signal during start-up is not lost.

If the node's request loop ever ends, or its relay connections cannot be remade, the process exits with an error, so the supervisor (Docker, systemd) restarts it.

The gateway's console server may fail to start, end, or fail to be remade, or its saved network settings may be unusable. In each case the gateway logs it, says so in `get_health`, and keeps serving LNURL. The server is brought back on the next look.

The node's and the gateway's audit logs (`audit.jsonl`) are kept under 1 MiB, and its relay results in memory under 20,000 entries, so neither grows without bound.

Logs are quiet by default. Libraries that would log every refused or undecryptable event are silenced, so junk traffic cannot fill the disk.
