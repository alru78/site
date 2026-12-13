---
title: Host the dashboard
description: Serve deadhop's static dashboard over HTTPS with the right headers and config.json, behind Caddy or any web server, and sign in with your Nostr key.
---

# Host the dashboard

The dashboard is a static page. It talks to the service only through the relays, so it can live on the node, on a small server or on a static host.

## With Compose

The `dashboard` container serves it on port 8080 inside Docker and writes its `config.json` at start, from the service's public keys and your relays. The relays are `DEADHOP_DASHBOARD_RELAYS` if set, otherwise `DEADHOP_RELAYS`. If the administration key listens on other relays than the public key, list those in `DEADHOP_DASHBOARD_ADMIN_RELAYS`. [Run it with Docker Compose](./deploy-compose.md#_6-reach-the-dashboard) shows how to publish that port on loopback. Then put TLS in front, for example with Caddy.

```text
pay.example.com {
	reverse_proxy 127.0.0.1:8080
	header {
		Content-Security-Policy "frame-ancestors 'none'"
		X-Content-Type-Options nosniff
		Referrer-Policy no-referrer
	}
}
```

## Anywhere else

1. Build it from [deadhop/js](https://github.com/deadhop/js) (Node 22 or newer):

   ```sh
   git clone https://github.com/deadhop/js && cd js
   npm ci && npm run build --workspace dashboard      # → dashboard/dist/
   ```

2. Put a `config.json` next to `index.html`, starting from `dashboard/public/config.example.json`.

   ```json
   {
     "serverPubkey": "<deadhop pubkey>",
     "adminPubkey": "<deadhop pubkey admin>",
     "relays": ["wss://relay.example.com"]
   }
   ```

   `deadhop pubkey` and `deadhop pubkey admin` print the two keys on the service's host. With Compose, use `docker compose run --rm --no-deps deadhop pubkey` and `… pubkey admin` ([Commands](./cli.md)). `relays` are the relays the service listens on.

3. Serve `dist/` over HTTPS with these headers. A `<meta>` policy cannot express the first.

   ```text
   Content-Security-Policy: frame-ancestors 'none'
   X-Content-Type-Options: nosniff
   Referrer-Policy: no-referrer
   ```

## Sending an invoice to a customer

On **Invoices**, choose the drop and **Copy payment link**. The link opens the invoice's own page (`…/#/pay/<id>`) on your dashboard, without signing in, and follows the payment live as it goes from awaiting to seen to paid. **Open payment page** shows it to you.

For a customer to open that link, the dashboard must be reachable over HTTPS at a public address. Only the static page is public. The service behind it still opens no port.

Do not publish it from home. Forwarding a port on your router to the dashboard puts your home address on every payment link. Host the page somewhere else instead, on a static host or a small server ([Anywhere else](#anywhere-else)). It talks to the service through the relays, so it can live anywhere.

You can also send the payment details yourself. Without a public dashboard, open the drop, **Copy address** and send it with the amount, or show the QR code. The service sees the payment either way; the customer just does not get the live status page.

## Several services on one server

Under **Keys**, **Add invoice key** gives another service its own address. It takes a name, a permanent id, a colour, and the invoice key whose relays and routes it starts with. Copy its npub (or the ready `createDeadhop` snippet) into that service's checkout. Its invoices are booked to it, so **Invoices** can be filtered by key, the **Overview** shows each key's takings, and the **Ledger** totals every key for a period, archived keys included. All keys pay into the one wallet. Archive a key to stop it serving; its invoices stay, and **Restore** brings it back with the same npub. The relays each key uses are set under **Network**, one column per key.

The dashboard's own `config.json` keeps naming the original key (`serverPubkey`), and payment links open on it whichever key the invoice came in on.

## What the page does

The page has a strict Content-Security-Policy and requests nothing but `config.json` and the relay websockets. It refuses to run inside a frame. At the bottom it shows the service key it talks to, so customers can compare it with the one you publish.

It also follows relay changes you make from the dashboard. The service writes its live relays to a shared `relays.json` that the page reads (Compose sets this up).

## Set up from the dashboard

A service that has never been set up (no operator: `DEADHOP_ADMINS` unset and `DEADHOP_PUBLIC_INVOICING` unset or false, and no database yet; `DEADHOP_ELECTRUM` may already be set, as Umbrel and StartOS do) does not exit. It waits idle and writes `setup.json` next to the dashboard, with the names of the settings it lacks (never a value). The page then shows a setup instead of the sign-in, in five steps.

1. Network and wallet. Keep the key the wallet service generated, or paste your own (the page shows its first receive address to check in your wallet).
2. Chain backend. Give your Electrum server; the page shows the command that prints its certificate fingerprint.
3. Operators. Paste a public key, ask your browser extension for one, or create a passkey (below).
4. Access and relays. Set public invoicing, the relays, an optional name and an optional SOCKS proxy.
5. Review and copy. The page gives the settings as `.env` (Docker Compose), Coolify, compose `environment:`, systemd, shell `export` or a Kubernetes Secret.

On Umbrel and StartOS (`DEADHOP_DASHBOARD_PLATFORM`, set by their packages) the page skips what the platform sets (the network, the Electrum server, the generated wallet) and ends with the fields for that platform's settings instead. See [Run it on Umbrel](./deploy-umbrel.md) and [Run it on StartOS](./deploy-startos.md).

Paste them where your host keeps its environment and restart the service; the page then shows the sign-in. Nothing typed on the setup page is sent anywhere, so whoever opens it first cannot take the service over. Applying the settings needs access to the host.

### Passkey operators

Where the browser's password manager supports the WebAuthn PRF extension (Google Password Manager in Chrome works; Safari and Firefox depend on the version and the password manager), the setup page, and later **Operators › Add a passkey**, can create a passkey and make an operator key from it. Operators checks the passkey once more before adding its key. The Nostr key is derived from the passkey each time you use it and kept in memory only.

A passkey works only on the address it was made on, so create it on the dashboard's final address, over HTTPS. It cannot be recovered or exported. Add a second operator, with another passkey or a browser extension key.

## Sign in

Choose **Sign in with passkey** if you made a passkey operator during setup or under **Operators** (the button shows where the browser supports it). Or use a browser extension that holds a Nostr key (NIP-07) and choose **Use browser extension**. A key listed in `DEADHOP_ADMINS`, or added under **Operators**, gets the operator view. Use a key made only for this service. With an extension, expect one more signature request per relay connection when a relay asks for NIP-42 AUTH (as [deadhop relay](./relay/index.md) does). The signature proves your key, so the relay delivers the replies addressed to it.

Pasting a secret key also works; the page keeps it in memory only.

## Tested

The Caddy example was run with Caddy 2, with the site address changed to `localhost`. It served the dashboard over HTTPS with the three headers above. The Compose dashboard behind a loopback port was tested on regtest.
