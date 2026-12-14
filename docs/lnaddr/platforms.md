---
title: Run the node on Umbrel or StartOS
description: Install lnaddr-node next to LND on umbrelOS or StartOS, give your gateway its key, then enter the gateway's key and your addresses in the platform's settings.
---

# Run the node on Umbrel or StartOS

> **Beta.** deadhop lnaddr is beta software. Start with small amounts.

On umbrelOS and StartOS, `lnaddr-node` comes as an app that runs next to the platform's LND. The app opens no port to the internet. The gateway still runs on a public host that serves your domain, as the [quick start](quickstart.html) shows, because wallets need a web address to reach.

You need LND on the same machine, with a wallet: *Lightning Node* on umbrelOS, or *LND* on StartOS. You also need a gateway on a public host, and its key, which `lnaddr-gateway pubkey` prints.

## Install

On umbrelOS, add deadhop's community app store (`https://github.com/deadhop/umbrel`) in the App Store, then install *deadhop lnaddr*. On StartOS, sideload the `.s9pk` file for your machine from the [releases](https://github.com/deadhop/deadhop-lnaddr-startos/releases).

## Set it up

Open the app. Its status page shows this node's key and what to do next. Until it has its settings, the node waits instead of exiting.

On the gateway, add that key as a node (`LNADDR_GATEWAY_NODE`, or a `[[nodes]]` entry in its configuration file) and restart it.

Then enter the gateway's key under *Gateway keys*, and your names under *Addresses* (`you` for `you@yourdomain`). On umbrelOS the settings are behind a right-click on the app's icon, then *Settings*. On StartOS they are in *deadhop lnaddr › Actions › Configure*. The node restarts and starts serving, and the status page then shows its relays, its addresses and any error from LND.

*Relays through Tor* sends every relay connection through the platform's Tor and locks the proxy, so relays never see your address. On StartOS it needs the Tor service.

## What the app gets from LND

On umbrelOS the node reads LND's own `invoice.macaroon`, which can make and read invoices and nothing else, and pins LND's certificate. Like every Umbrel Lightning app, its container can read LND's data directory, read-only.

On StartOS it reads the `payments` credentials that StartOS's LND exports for other apps. StartOS has no invoice-only macaroon to export, and this one can also send payments. The node only makes and reads invoices. If that difference matters to you, run the node on another host with an invoice-only macaroon, as [backends](backends.html) describes.

StartOS also serves LND to other apps through its own TLS proxy, so the node checks that proxy's certificate against the StartOS authority that comes with LND's certificate, instead of pinning LND's certificate as on umbrelOS.

The settings the package sets itself are listed in [node configuration](node.html#node-platforms).
