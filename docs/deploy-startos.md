---
title: Run it on StartOS
description: Sideload deadhop payments on StartOS 0.4, choose its Electrum server, set it up from the dashboard and Configure, and take your first payment to your own wallet.
---

# Run it on StartOS

deadhop payments runs on [StartOS](https://start9.com) 0.4 as a package from
[deadhop/deadhop-payments-startos](https://github.com/deadhop/deadhop-payments-startos). It runs two
daemons:

| Daemon | What it does | Network |
| --- | --- | --- |
| `server` | The payment service. Watch-only. | outbound only: relays and your Electrum server |
| `dashboard` | The dashboard, the package's **Dashboard** interface. | reached through StartOS |

Payments go to your own wallet. deadhop runs no wallet on StartOS. You give it your wallet's
account public key, and nothing on the server can spend what it receives. StartOS cannot keep one
container of a package off the network, so the generated offline wallet stays with
[Docker Compose](./deploy-compose.md) (see [Platform support](./install.md#platform-support)).

You need:

- StartOS 0.4, with **Fulcrum** or **Electrs** installed and synced, or an Electrum server
  elsewhere that you run.
- The **account public key** (xpub or zpub) of an account only deadhop uses. See [Receive to your own wallet](./xpub/index.md).
- A browser that can make a passkey, or a Nostr extension, to sign in with.

## 1. Sideload it

1. Download `deadhop-payments_x86_64.s9pk` (or `_aarch64.s9pk` for an ARM server) from the
   [releases page](https://github.com/deadhop/deadhop-payments-startos/releases).
2. In StartOS, choose **Sideload**, then pick the file. Check that it is signed by
   `SHA256:JNnkNV7moc8G6sjCIecE0D/hbW7YsNqBxBq6DsaiFqM` (deadhop's package key), then **Install**.

## 2. Choose the indexer

The service page shows a required task, **Choose indexer**:

- With **Fulcrum on this server** or **Electrs on this server**, StartOS starts deadhop once it is
  running.
- **External Electrum server (advanced)** asks for the host, port, TLS and its network. Use your
  own, because the server learns which addresses are yours. Prefer TLS for anything off this machine.

Then **Start** the service.

## 3. Answer the setup page

Open the **Dashboard** interface over HTTPS (trust your server's Root CA first, as StartOS asks,
because passkeys need a secure connection). With no operator yet, the service waits in **setup mode**, and
the dashboard shows a setup page. StartOS has set the Electrum server, so it asks for your account
key (and shows its first receive address to check), your operators (a passkey, a Nostr extension
or a pasted key) and the relays. Its last step lists the values for Configure.

## 4. Configure

In StartOS, open **Actions & Config → Configure** (also offered as a task). Enter the values the setup page
listed and submit. StartOS restarts the service, and its health check turns to *Serving through
its relays*.

| Field | Setting |
| --- | --- |
| Account key (xpub or zpub) | `DEADHOP_XPUB`, required |
| Operators | `DEADHOP_ADMINS`: Nostr public keys, comma-separated |
| Let anyone create invoices | `DEADHOP_PUBLIC_INVOICING` |
| Relays | `DEADHOP_RELAYS` |
| Service name | `DEADHOP_NAME` |

These are the same settings the Umbrel app offers. The full list is in
[Configuration](./configuration.md).

## 5. Sign in and check

Reload the dashboard and sign in. Check that **Overview** says *Serving* and that the first receive
address is the one your wallet lists. Then go through the [Production checklist](./deployment.md).

StartOS backs up the service's database, its Nostr keys and the settings; your funds are in your
own wallet.

## Privacy on StartOS

The package tells the service that it runs on StartOS, so the dashboard's privacy audit gives advice you can follow here:

- **Relays through Tor.** Install the Tor service from the Marketplace (it needs StartOS 0.4.3 or later), then turn on *Relays through Tor* in deadhop payments, Actions, Configure. Every relay connection then goes through Tor, and the proxy can only be changed there, not from the dashboard. Until then, relays see your server's public address, or your StartTunnel gateway's if outbound traffic goes through one.
- **Electrum.** Electrs or Fulcrum chosen in *Choose indexer* is on this server: the plain link to it never crosses your LAN, and the audit passes it. A server you enter as *External* really is elsewhere: use its TLS port and paste its certificate fingerprint in *Choose indexer*.
- **Open ports.** The dashboard runs in the same container as the service, on port 8080. The audit expects it; any other open port is still reported.

## Updating

Each deadhop release is followed by a package release, usually within a day and always within 7
days (the same day for a security fix). Sideload the new `.s9pk` over the installed one; settings
and data stay. Versions read `X.Y.Z:N`; a higher `N` is a packaging-only fix.

## Problems

- Installing, Configure or updates on StartOS: [deadhop-payments-startos issues](https://github.com/deadhop/deadhop-payments-startos/issues).
- Invoices, payments or the dashboard: [deadhop/server issues](https://github.com/deadhop/server/issues).

## Tested

This was tested on StartOS 0.4.2.1 with the package built by its CI. The package was sideloaded,
the external indexer pointed at a regtest electrs, and the setup page, Configure and sign-in were
run, then an invoice was created, paid and confirmed. The next release, signed by the package key,
was then sideloaded over it. The service key, settings and invoices stayed, and a passkey made at the `.local` interface signed in.
[Screenshots](https://github.com/deadhop/deadhop-payments-startos/tree/proofs/appliances).
