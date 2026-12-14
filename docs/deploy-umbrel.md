---
title: Run it on Umbrel
description: Install deadhop payments from its community store on umbrelOS, set it up from the dashboard and Umbrel's settings, and take a first payment to your own wallet.
---

# Run it on Umbrel

deadhop payments installs on [umbrelOS](https://umbrel.com) 2.0 or later from deadhop's community app
store, [deadhop/umbrel](https://github.com/deadhop/umbrel). It runs two containers next to your
Bitcoin Node.

| Container | What it does | Network |
| --- | --- | --- |
| `server` | The payment service. Watch-only. | outbound only: relays and the Electrum server Umbrel gives it |
| `dashboard` | The dashboard, opened from the deadhop payments icon over Umbrel's HTTPS. | reached through Umbrel |

Both have a read-only root filesystem, no Linux capabilities and a memory limit, and publish no port.

Payments go to your own wallet. On Umbrel deadhop runs no wallet of its own. You give it your
wallet's account public key, and nothing on the device can spend what it receives. The generated
wallet and the sweeper are for [Docker Compose](./deploy-compose.md) only (see
[Platform support](./install.md#platform-support)).

You need umbrelOS 2.0 or later, with **Bitcoin Node** and **Electrs** or **Fulcrum** (Umbrel offers to
install one if you have none). Wait until both are synced. You also need the **account public key**
(xpub or zpub) of an account only deadhop uses; [Receive to your own wallet](./xpub/index.md)
shows where your wallet keeps it. You sign in with a passkey or a Nostr extension, so use a
browser that can make a passkey, or install an extension.

## 1. Add the store and install

1. In umbrelOS open the **App Store**, then **⋯ → Community App Stores**.
2. Paste `https://github.com/deadhop/umbrel` and add it.
3. Open **deadhop**, then **deadhop payments**, and install it.

## 2. Answer the setup page

Open deadhop payments from its icon. A fresh install has no operator yet, so the service waits in
**setup mode**. It connects to nothing, and the dashboard shows a setup page instead of the
sign-in. Umbrel has already set the Electrum server and the network, so the page asks for three
things.

1. Your account key. The page shows its first receive address; check that your wallet lists it.
2. The operators. Create a passkey (Umbrel serves the app over HTTPS, which passkeys need), use a
   Nostr extension, or paste a public key.
3. Access and relays. Choose whether invoicing is public, which relays to use and a name for the
   dashboard header.

Its last step lists the values to enter in Umbrel, each with a copy button. Nothing typed on the
setup page leaves your browser.

## 3. Enter them in Umbrel's settings

Right-click the deadhop payments icon, then **Settings → Advanced → Environment variables**. Fill
in the fields the setup page listed (`DEADHOP_XPUB`, `DEADHOP_ADMINS`, and any others you changed),
and save. umbrelOS restarts the app.

| Setting | What it is |
| --- | --- |
| `DEADHOP_XPUB` | Required. Your wallet's account public key. |
| `DEADHOP_ADMINS` | The Nostr public keys allowed to operate the service, comma-separated. Required unless anyone may create invoices. |
| `DEADHOP_PUBLIC_INVOICING` | `true` lets anyone create invoices, each with proof of work: for a pay button on your site. |
| `DEADHOP_RELAYS` | The relays the service is reached through. Default: `wss://relay.contextvm.org,wss://nos.lol,wss://relay.damus.io`. |
| `DEADHOP_NAME` | The name customers see. |

The full list is in [Configuration](./configuration.md); the package sets `DEADHOP_ELECTRUM` and
`DEADHOP_NETWORK` itself.

## 4. Sign in and check

Reload the dashboard to get the sign-in. Sign in with the passkey or key you added. Before taking
a real payment, check that **Overview** says *Serving* and shows the chain height, and that the
first receive address (on Overview, or in the app's log) is the one your wallet lists.

The Overview warns that `DEADHOP_ELECTRUM` is plain TCP to another host. On Umbrel that link stays
inside the device, between two apps on Umbrel's own Docker network.

Then go through the [Production checklist](./deployment.md). The Umbrel dashboard is for you, on
your network. If customers should open payment links, see [Host the dashboard](./dashboard.md#anywhere-else).

## Privacy on Umbrel

The package tells the service that it runs on umbrelOS, so the dashboard's privacy audit gives advice you can follow here:

- **Relays through Tor.** Set `DEADHOP_USE_TOR` to `true` in the app's settings. Every relay connection then goes through umbrelOS's Tor, and the proxy can only be changed there, not from the dashboard. Until then, relays see your device's public address, or a VPN's if traffic leaves through one.
- **Electrum.** The link to umbrelOS's Electrs, or Fulcrum if you chose it instead, is plain TCP inside the device, never across your LAN: the audit passes it and no warning is shown.

## Updating

deadhop's store follows each deadhop release, usually within a day and always within 7 days (the
same day for a security fix). umbrelOS then offers the update on the app's page. Settings and data
stay. Packaging-only fixes show as `X.Y.Z-patch.N`.

## Problems

Report trouble with installing, settings or updates on Umbrel in [deadhop/umbrel issues](https://github.com/deadhop/umbrel/issues),
and trouble with invoices, payments or the dashboard in [deadhop/server issues](https://github.com/deadhop/server/issues).
To read the app's log, right-click the icon, then **Settings → Advanced → View logs**.

## Tested

This was tested on umbrelOS 2.0.1 with Bitcoin Node on regtest and Electrs. The app was installed
from the store and set up on the setup page with a passkey operator. The values were entered in
Umbrel's settings, the operator signed in, and an invoice was created and then paid and confirmed.
An update to the next release then kept the service key, settings and invoices, and a passkey
made at `umbrel.local` still signed in. [Screenshots](https://github.com/deadhop/umbrel/tree/proofs/appliances).
