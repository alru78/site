---
title: Overview
description: deadhop wallet sweeps the generated wallet's balance to your cold wallet once it reaches a threshold, by a plain send, a PayJoin or a CoinJoin.
---

# deadhop wallet

::: danger Alpha
The sweeper is alpha software, a stage behind the rest of deadhop (beta). It spends your coins, and there could be bugs. It has only been tested with small amounts: sweep only sums you can afford to lose. Known problems are in the [open issues](https://github.com/deadhop/wallet/issues); please report anything else you find.
:::

The sweeping wallet moves what deadhop received to a wallet you keep somewhere safer, on its own, once the balance is worth moving.

deadhop's [generated wallet](../deploy-compose.md#_4-write-down-the-recovery-phrase) is convenient but sits on a server. `deadhop-wallet` holds its funds and, once the confirmed balance reaches a threshold you set, sends everything to a fresh address of your cold wallet. There are three ways to send it.

| Mode | What happens |
| --- | --- |
| `send` (default) | One transaction pays every confirmed coin to the next unused address of your cold wallet. |
| `payjoin` | A [BIP-78](https://github.com/bitcoin/bips/blob/master/bip-0078.mediawiki) PayJoin to an online receiver you run, named by a fresh URI for each sweep. The receiver adds a coin of its own, so the transaction does not show which inputs are whose. The funds go to that receiver, not to your cold wallet. |
| `coinjoin` | A [joinstr](https://docs.joinstr.xyz/protocol/) round over Nostr: your coins are mixed with equal-amount outputs of other peers before they reach your cold wallet. |

## What it will not do

It will not change where money goes on a remote request. The destination, mode, threshold and fee cap come from the host's environment only, and nothing reachable over Nostr can change them.

It will not make a wallet. It reads the recovery phrase the offline `wallet` container made, read-only, and a missing phrase never turns into a new, empty wallet. It also refuses to start if the phrase is not the wallet the payment service watches.

It does not sign blindly. Before every signature it checks that it spends only its own coins, that the destination gets at least what it should, and that it loses no more than the allowed fee.

## When to use it

Use it with the generated wallet, when you want payments to end up in cold storage without doing it by hand. If deadhop already receives to [your own wallet](../xpub/index.md), there is nothing to sweep. The sweeper says so and idles.

## Where to go next

Start with [Sweep to your cold wallet](./sweep.md), which sets it up with a plain send. The other modes are covered in [Sweep with PayJoin](./payjoin.md) and [with CoinJoin](./coinjoin.md). [How sweeping works](./how-it-works.md) covers finding the coins, the checks, and what happens when something fails. Every setting is in [Configuration and commands](./configuration.md).
