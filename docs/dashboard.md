---
title: Host the dashboard
description: Serve deadhop's static dashboard over HTTPS with the right headers and config.json, behind Caddy or any web server, and sign in with your Nostr key.
---

# Host the dashboard

The dashboard is a static page. It talks to the service only through the relays, so it can live anywhere: on the node, on a small server, or on a static host.

## With Compose

The container listens on port 8080 inside Docker. It writes the public keys and the explicit `DEADHOP_DASHBOARD_RELAYS` list to `config.json`. Anyone who can reach the page can read that file before signing in. The image requires that list. Compose supplies public defaults independently of `DEADHOP_RELAYS`. If you change the service relays, choose at least one matching invoice relay for the browser.

[Run it with Docker Compose](./deploy-compose.md#_6-reach-the-dashboard) shows how to publish the port on loopback. Put TLS in front, for example with Caddy.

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

## Separate administration and checkout

Use one public instance for customer payments and a second instance reachable only by operators. Both may use the same public keys. Keep the public instance on the invoice relays. Keep private addresses out of its environment, static assets and proxy routes.

On the **restricted instance only**, set `DEADHOP_DASHBOARD_OPERATOR_ONLY=true` and `DEADHOP_DASHBOARD_ADMIN_RELAYS` to the operator relay list. The flag permits publishing the list to that instance's visitors. Enforce access at the network or proxy before starting it. The flag provides no authentication. Serve operator-only static configurations with the same restriction. Share payment links using the public dashboard origin.

When upgrading, replace the dashboard and service together. Remove any old static copies of `relays.json`, refresh cached configuration and check both JSON paths as a signed-out visitor. The dashboard returns 404 for the old relay feed. Previously exposed private addresses may need to change.

## Anywhere else

1. Build it from [deadhop/js](https://github.com/deadhop/js) (Node 22 or newer):

   ```sh
   git clone https://github.com/deadhop/js && cd js
   npm ci && npm run build --workspace dashboard      # → dashboard/dist/
   ```

2. Put a `config.json` next to `index.html`, from `dashboard/public/config.example.json`:

   ```json
   {
     "serverPubkey": "<deadhop pubkey>",
     "adminPubkey": "<deadhop pubkey admin>",
     "relays": ["wss://relay.example.com"]
   }
   ```

   `deadhop pubkey` and `deadhop pubkey admin` print the two keys on the service's host; with Compose, `docker compose run --rm --no-deps deadhop pubkey` and `… pubkey admin` ([Commands](./cli.md)). `relays` are the relays the service listens on.

3. Serve `dist/` over HTTPS with these headers. A `<meta>` policy cannot express the first:

   ```text
   Content-Security-Policy: frame-ancestors 'none'
   X-Content-Type-Options: nosniff
   Referrer-Policy: no-referrer
   ```

## Sending an invoice to a customer

On **Invoices**, choose the drop and **Copy payment link**. The link opens the invoice's own page (`…/#/pay/<id>`) on your dashboard, without signing in, and follows the payment live: awaiting, seen, paid. **Open payment page** shows it to you.

For a customer to open that link, the dashboard must be reachable over HTTPS at a public address. That is only the static page: the service behind it still opens no port.

**Do not publish it from home.** Forwarding a port on your router to the dashboard puts your home address on every payment link. Host the page somewhere else instead: a static host or a small server ([Anywhere else](#anywhere-else)). It talks to the service through the relays, so it can live anywhere.

**Or send the payment details yourself.** Without a public dashboard, open the drop, **Copy address** and send it with the amount, or show the QR code. The service sees the payment either way; the customer just does not get the live status page.

## Several services on one server

Under **Keys**, **Add invoice key** gives another service its own address: a name, a permanent id, a colour, and the invoice key whose relays and routes it starts with. Copy its npub (or the ready `createDeadhop` snippet) into that service's checkout. Its invoices are booked to it, so **Invoices** can be filtered by key, the **Overview** shows each key's takings, and the **Ledger** totals every key for a period, archived keys included. All keys pay into the one wallet. Archive a key to stop it serving; its invoices stay, and **Restore** brings it back with the same npub. The relays each key uses are set under **Network**, one column per key.

The dashboard's own `config.json` keeps naming the original key (`serverPubkey`): payment links open on it whichever key the invoice came in on.

## What the page does

- It has a strict Content-Security-Policy and requests nothing but `config.json` and the relay websockets.
- It refuses to run inside a frame.
- It shows the service key it talks to at the bottom, so customers can compare it with the one you publish.
- It uses only the hosted list. Update the browser configuration before moving the last relay it shares with the service.

## Set up from the dashboard

A service that has never been set up (no operator: `DEADHOP_ADMINS` unset and `DEADHOP_PUBLIC_INVOICING` unset or false, and no database yet; `DEADHOP_ELECTRUM` may already be set, as Umbrel and StartOS do) does not exit: it waits idle and writes `setup.json`, the names of the settings it lacks (never a value), next to the dashboard. The page then shows a setup instead of the sign-in, in five steps:

1. **Network and wallet:** keep the key the wallet service generated, or paste your own (the page shows its first receive address to check in your wallet).
2. **Chain backend:** your Electrum server, and the command that prints its certificate fingerprint.
3. **Operators:** paste a public key, ask your browser extension for one, or create a passkey (below).
4. **Access and relays:** public invoicing, relays, an optional name and SOCKS proxy.
5. **Review and copy:** the settings as `.env` (Docker Compose), plain environment variables, compose `environment:`, systemd, shell `export` or a Kubernetes Secret.

On Umbrel and StartOS (`DEADHOP_DASHBOARD_PLATFORM`, set by their packages) the page skips what the platform sets (the network, the Electrum server, the generated wallet) and ends with the fields for that platform's settings instead: [Run it on Umbrel](./deploy-umbrel.md), [Run it on StartOS](./deploy-startos.md).

Paste them where your host keeps its environment and restart the service; the page then shows the sign-in. Nothing typed on the setup page is sent anywhere, so whoever opens it first cannot take the service over: applying the settings needs access to the host.

### Passkey operators

Where the browser's password manager supports the WebAuthn PRF extension (Google Password Manager in Chrome works; Safari and Firefox depend on the version and the password manager), the setup page, and later **Operators › Add a passkey**, can create a passkey and make an operator key from it. Operators checks the passkey once more before adding its key. The Nostr key is derived from the passkey each time you use it and kept in memory only. Two things to know:

- A passkey works only on the address it was made on. Create it on the dashboard's final address, over HTTPS.
- It cannot be recovered or exported. Add a second operator, another passkey or a browser extension key.

## Sign in

Choose **Sign in with passkey** if you made a passkey operator during setup or under **Operators** (the button shows where the browser supports it). Or use a browser extension that holds a Nostr key (NIP-07) and choose **Use browser extension**. A key listed in `DEADHOP_ADMINS`, or added under **Operators**, gets the operator view. Use a key made only for this service. With an extension, expect one more signature request per relay connection when a relay asks for NIP-42 AUTH (as [deadhop relay](./relay/index.md) does): it proves your key so the relay delivers the replies addressed to it.

Pasting a secret key also works; the page keeps it in memory only.

## Tested

The Caddy example was run with Caddy 2, with the site address changed to `localhost`: it served the dashboard over HTTPS with the three headers above. The Compose dashboard behind a loopback port was tested on regtest.
