---
title: Roadmap
description: What deadhop does not do yet, including driving the sweeper from the dashboard, PayJoin v2, CoinJoin interoperability, SPV verification and push notifications.
---

# Roadmap

These are not built yet.

The dashboard cannot drive the sweeper. The sweeping wallet
([`deadhop-wallet`](https://github.com/deadhop/wallet)) is built. It makes a simple send, a
PayJoin or a CoinJoin once the balance reaches a threshold, with its destination and limits set
on the host. The sweep policy in the dashboard is still a separate, stored setting that the
sweeper does not read.

CoinJoin interoperability needs PSBT version 2 and the LSAG recovery phase of joinstr, and rounds
tested against joinstr's other clients. PayJoin v2 (BIP-77, asynchronous, through a directory) is
also missing.

SPV verification would check merkle proofs against a header chain, to reduce trust in the
Electrum server.

Push notifications would report status changes instead of polling, and webhooks would serve shop
back ends.

Receive addresses do not use Taproot (BIP-86) yet.

Signed address attestations from an offline key would let customers verify that an address
belongs to the merchant.
