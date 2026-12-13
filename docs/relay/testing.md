---
title: Testing
description: How deadhop relay is tested, with 100 percent line and function coverage, real sockets, real nostr-sdk clients, and deadhop's own end-to-end suites.
---

# Testing

## Unit and socket tests

```sh
just check     # in a checkout of deadhop/relay; its CI runs the same
```

This runs `cargo fmt --check` and `cargo clippy -D warnings`, then every test under `cargo llvm-cov` with **100% line and function coverage enforced**, then the release build.

The tests use real sockets throughout.

The ContextVM round trip goes through nostr-sdk, the library deadhop uses. The service is challenged and authenticates on its own, a request reaches it, and its gift-wrapped reply reaches the client. A client cannot reply on anyone's behalf. Probation is also tested through nostr-sdk: with the relay full of strangers, deadhop's client is let in on probation, authenticates, and its held subscription starts.

A request sent while the service is away is held and delivered when the service subscribes and authenticates. This includes nostr-sdk's own reconnect and resubscribe, and the recipient gets the held requests with no `MAX_LIMIT` cut. One address gets two probation slots and then `503`, while the service still gets in from another address. With public URLs set, an AUTH naming any other host (such as the one the client dialled) is refused.

The service is never cut off. When it is backed up, the relay refuses new requests to it, and a full queue refuses messages without closing the connection. Transient write errors are retried; permanent ones close the connection.

Read privacy has its own tests. A subscription to a whitelisted key's requests waits for that key's AUTH and is closed without it. Requests and replies reach only a connection that proved their recipient, whitelisted or not. Persistent gift wraps to or from a whitelisted key are refused.

The limit tests cover probation over the per-address and total limits, reserved slots, and `503` when they are full. They also cover the handshake budget, message-rate strikes, per-address write budgets and oversized messages. Silent peers are pinged, then closed, and a reader that stops reading is cut off alone.

Every refusal is exercised: malformed messages, unknown verbs, unscoped and oversized subscriptions, refused kinds, bad signatures and duplicates. The page tests request NIP-11, both status pages, assets, `HEAD` and other methods, and check the trusted-proxy header, of which only the last `X-Forwarded-For` entry counts. The binary is tested for its exit codes, the whitelist file, a busy port, and a clean stop on SIGTERM and SIGINT. Property tests compare the relay's NIP-01 event ids with nostr-sdk's for arbitrary text, including control characters, quotes and non-ASCII.

## With deadhop itself

The relay was checked against the real deadhop service and dashboard on the regtest stack (`just up`), with the relay as the **only** relay, both service keys whitelisted:

| Suite | Tests | Result |
| --- | ---: | --- |
| Dashboard end-to-end (`management`, `payment`, `browser` in real Chrome) | 11 | pass |
| Components (deadhop/js `packages/e2e`: each framework's PayButton from click to paid, and the proof-of-work miners) | 6 | pass |
| Client (deadhop/js `packages/client` checkout) | 4 | pass |

Across those runs the relay refused nothing and dropped nothing. deadhop's relay health check passed against it, and both keys showed as authenticated on the operator page.

## Load

Load is measured with `just bench` in deadhop/relay, in a container and never on a desktop. See [Performance](./performance.md).
