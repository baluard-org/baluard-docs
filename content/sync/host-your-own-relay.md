+++
title = "Host your own relay"
description = "Run the peer-to-peer helper relay on your own machine, behind Caddy or Tailscale Funnel."
weight = 7
template = "page.html"

[extra]
+++

Peer-to-peer sync connects your devices directly when the network allows it. When a direct path does not work, for example behind two strict routers, the devices fall back to a relay: a small helper that passes encrypted traffic between them. Baluard ships a default relay for this. You can run your own instead, on hardware you control.

## What the relay is

The relay is vault-free. It stores nothing, holds no keys, and cannot read your vault: it forwards opaque encrypted frames between exactly two devices and forgets them. It keeps no logs. It answers one counters endpoint (`GET /stats`) with totals like frames relayed and rooms rejected, never per-client detail.

A relay can still see connection metadata: who connects, when, and frame sizes. Your devices stay the only holders of vault content.

## The easy way: the desktop app

The desktop app can host a relay with one switch. Open **Settings -> Sync** and press **Host relay for my devices**. The relay runs while the app runs and listens on `127.0.0.1:6010`. Put your reverse proxy in front of that address to reach it from outside, as shown below.

## The command line way

The CLI ships the same relay:

```bash
baluard relay
```

It listens on `127.0.0.1:6010` and prints the address. The flags:

| Flag | Default | Meaning |
|------|---------|---------|
| `--listen` | `127.0.0.1:6010` | Address to serve. Plain HTTP; TLS belongs at your proxy. |
| `--max-rooms` | `256` | Concurrent device pairs. |
| `--max-rooms-per-ip` | `4` | Rooms one address can create. |
| `--trust-proxy` | off | Count rooms by `X-Forwarded-For` instead of the socket address. Set it only behind your own proxy, or a client could spoof the accounting. |

The relay needs no vault, no unlock, and no daemon. A small machine can run it 24/7.

## Run it as a service

A systemd user unit keeps the relay alive across reboots. Save this as `~/.config/systemd/user/baluard-relay.service`:

```ini
[Unit]
Description=Baluard peer-to-peer relay

[Service]
ExecStart=%h/.local/bin/baluard relay --listen 127.0.0.1:6010
Restart=on-failure

[Install]
WantedBy=default.target
```

Then: `systemctl --user enable --now baluard-relay`.

A user unit starts at login. For a headless box that must run before you log in, run `loginctl enable-linger <your-user>` once.

## Put TLS in front

Devices connect with HTTPS WebSocket URLs, so the relay needs a TLS front. Two setups cover most homes.

### Caddy

Caddy gets a certificate from Let's Encrypt for you:

```
relay.example.com {
    reverse_proxy 127.0.0.1:6010
}
```

Point the site at your relay address, reload Caddy, and your devices can use `wss://relay.example.com/p/...` addresses.

Caddy sets `X-Forwarded-For` to the client address, so add `--trust-proxy` to the relay if the per-address room limits matter to you. This matters more than it sounds: without it, every visitor shares the one proxy address and its room budget.

### Tailscale Funnel

Tailscale Funnel publishes a local service to the internet through your tailnet, with Tailscale issuing the certificate:

```bash
tailscale funnel 6010
```

Funnel sets `X-Forwarded-For`, so add `--trust-proxy` to the relay if the per-address room limits matter to you.

One note that applies to any front proxy: the proxy becomes a second holder of connection metadata, alongside the relay. That is inherent to publishing a service to the internet, and neither the proxy nor the relay sees vault content.

## Limits and close codes

The relay closes connections with WebSocket close codes, and every close means one thing: the relay refused or the peer went away. Your devices treat any close the same way and show "device unreachable".

| Code | Meaning |
|------|---------|
| 1008 | The room already has its two devices, or a room limit was hit. |
| 1002 | A non-encrypted (text) frame arrived. |
| 1001 | The other device left or stopped responding. |
| 4001 | No traffic for 120 seconds, the pair never completed within 120 seconds, or the connection broke. |
| 4002 | The session passed 24 hours. |

A frame over the 64 KiB cap never gets a close code: the WebSocket decoder rejects it at the boundary and the connection simply ends. Devices treat that like any other close.

Rooms expire by themselves. There is no admin surface and nothing to clean up.

If you would rather not publish the counters, hide `/stats` at your proxy. With Caddy, a `@stats path /stats` matcher that answers `403` before the reverse proxy does it.
