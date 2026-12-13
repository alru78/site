---
title: How sweeping works
description: How deadhop's sweeping wallet finds every coin, checks each transaction before signing, keeps state, and what it does when a sweep cannot go ahead.
---

# How sweeping works

## Three containers, one phrase

The offline **`wallet`** container (`deadhop wallet serve`) generates the recovery phrase and keeps it. It has no network. The **payment service** sees only the account public key. The **sweeper** (`deadhop-wallet`) reads the phrase, read-only. It has network access to the Electrum server and, depending on the mode, to the PayJoin receiver or the CoinJoin relay.

The sweeper refuses to start if the phrase does not belong to the account key the payment service watches (`DEADHOP_XPUB_FILE`). If the service uses your own `DEADHOP_XPUB`, the keys are elsewhere, and the sweeper says so and idles.

## Finding the coins

The payment service gives every invoice its own address, and most invoices are never paid. A wallet's usual scan, which stops after 20 unused addresses, would miss funds. So the payment service writes its next unused address index to a shared file after every poll (`DEADHOP_INDEX_FILE`). The sweeper scans every address below it, plus `DEADHOP_WALLET_GAP` (50) beyond the last used one.

## Before every signature

The transaction may have been built by the sweeper itself, by a PayJoin receiver or by CoinJoin peers. Whoever built it, the sweeper checks three things before it signs.

1. It spends only its own coins, and their values are described correctly.
2. At least the expected amount reaches the approved scripts. That is the destination, or for a premix its own change.
3. It loses no more than the allowed cost. For a send or a premix that is the fee cap, for a PayJoin the original's fee, and for a CoinJoin joinstr's 15,000 sats.

## State

`sweeper.json` in `DEADHOP_WALLET_STATE_DIR` records the next destination and change index, every PayJoin URI already paid (each is paid once), and the last 100 sweeps (`deadhop-wallet status`).

A sweep is recorded as soon as the Electrum server accepts its transaction, and is marked unconfirmed at first. Every poll checks unconfirmed sweeps against the destination's history. A mined sweep is marked confirmed with its block height. A sweep the server has not known for an hour is marked abandoned. It was dropped without being mined, its coins are still in the wallet, and the next sweep picks them up.

## When something fails

With many coins, at most 400 inputs go into one transaction, largest first. A coin worth less than the fee of its own input is left alone. The rest goes at the next poll.

If fees are above the cap, there is no fresh PayJoin URI, or a CoinJoin round does not fill, the balance stays where it is and the next poll tries again.

If the PayJoin receiver is unreachable, or its proposal fails a check, the signed original is broadcast instead. That is an ordinary payment to the receiver's address.

In a CoinJoin, every signature covers every output, so this wallet's output gets its amount or the transaction is invalid. An abandoned round spends nothing.

## Limits

PayJoin is BIP-78 (v1) only. The joinstr support uses PSBT version 0, has no LSAG recovery phase, and has been tested only between deadhop wallets. Only P2WPKH (BIP-84) coins are supported. CoinJoin has no fallback. Without peers, nothing leaves until a round fills or you change the mode.

The open risks of holding funds on a server are in [Security](../security.md#open-risks-you-are-accepting).
