Mercurygram receives Telegram's WebPush notifications through a gateway that
folds the `Encryption` and `Crypto-Key` headers into the request body, because
UnifiedPush distributors forward only the body. The default gateway is
`https://p2p.belloworld.it/`; this page is about running your own.

All three implementations expose the same routes:

| Method | Path | What it does |
|---|---|---|
| `POST` | `/aesgcm?e=<url>` | WebPush: folds the headers into the body, forwards to your distributor endpoint |
| `PUT` | `/<url>` | Simple Push: waits 200 ms for a matching POST; suppresses the duplicate wake-up if one arrived, else forwards the wake-up |
| `POST` `PUT` | `/fcm/<token>` | Same, but the destination is FCM and the gateway VAPID-signs the push (only needed for the built-in **Google FCM** distributor entry) |

# Using Cloudflare Workers

This is totally free, since Cloudflare Workers Free tier gives you 100,000
requests per day, that should be enough for anybody for a private gateway.

Register/login to https://www.cloudflare.com/, open the
[Workers playground](https://workers.cloudflare.com/playground), replace the
sample code with
[`Gateways/CloudflareWorker/worker.mjs`](https://github.com/Mercurygram/Mercurygram/blob/Mercurygram/Gateways/CloudflareWorker/worker.mjs),
press Deploy, set a short name (for example `tg-aesgcm-proxy`) and press Deploy
again.

Now you can just use the url shown after _Preview your Worker_ (for example:
https://tg-aesgcm-proxy.your_username.workers.dev/) as _UnifiedPush PUT to POST
gateway_ in _Notifications and Sounds_ Mercurygram settings.

Done!

The Worker accepts requests only from the Telegram server ranges published at
https://core.telegram.org/resources/cidr.txt, so it is not an open relay.

The `/fcm/` route needs a VAPID key pair, which cannot travel in a playground
deployment. If you use the built-in **Google FCM** distributor entry, deploy with
[wrangler](https://developers.cloudflare.com/workers/wrangler/) instead:

```
$ git clone https://github.com/Mercurygram/Mercurygram.git
$ cd Mercurygram/Gateways/CloudflareWorker
$ node generate-vapid.mjs                 # or reuse a key pair you already have
$ wrangler secret put VAPID_PRIVATE_KEY   # the VAPID_PRIVATE_KEY= value it printed
$ wrangler secret put VAPID_PUBLIC_KEY    # the VAPID_PUBLIC_KEY= value it printed
$ wrangler deploy
```

`generate-vapid.mjs` uses nothing beyond the Node that `wrangler` already
requires, so the Rust gateway does not have to be installed to mint a key pair.
The key pair it prints is the same format the Rust binary prints, and works in
either gateway.

Then paste the same public key into _Notifications and Sounds_, next to the
gateway URL. See [The FCM route](#the-fcm-route) below.

# Self-hosted on VPS / server

There are two implementations for a server:

- **Rust** - the production gateway, in its own repository:
  https://github.com/Mercurygram/aesgcm-proxy . A prebuilt multi-arch container
  image is published to `ghcr.io/mercurygram/aesgcm-proxy`.
- **Python** - a reference implementation, in the main repository:
  https://github.com/Mercurygram/Mercurygram/tree/Mercurygram/Gateways/Python .
  It covers the two UnifiedPush routes only: no `/fcm`, no VAPID signing, so the
  built-in **Google FCM** distributor entry needs the Rust gateway or the Worker.

Either way the gateway listens on a loopback port and you put a reverse proxy
(like nginx) in front of it on a standard port (80 for http, 443 for https).

## Rust (container)

The quickest production setup uses the published image. It binds `0.0.0.0:8001`
inside the container:

```
$ podman run -d --name aesgcm-proxy -p 127.0.0.1:8001:8001 ghcr.io/mercurygram/aesgcm-proxy:latest
```

(`docker run` works the same way.) Then point your reverse proxy at
`127.0.0.1:8001`, see the nginx block below.

For a managed rootless deployment the repository ships a podman Quadlet unit,
`aesgcm-proxy.container`: copy it to
`~/.config/containers/systemd/aesgcm-proxy.container`, then
`systemctl --user daemon-reload && systemctl --user enable --now aesgcm-proxy`.

## Rust (bare metal)

```
$ cargo build --release
```

The default build links the system OpenSSL. For a fully static binary with no
OpenSSL dependency, build with `rustls`:

```
$ cargo build --release --no-default-features --features rustls
```

Without socket activation the binary binds `127.0.0.1:8001`; `LISTEN_ADDR`
overrides that. The repository also ships hardened `aesgcm-proxy.service` /
`aesgcm-proxy.socket` systemd units, which pass the listening socket to the
process (so `LISTEN_ADDR` is unused there).

## The FCM route

Only needed if you use the built-in **Google FCM** distributor entry (the one
that needs no distributor app but lets Google see that a notification was
delivered). FCM accepts a push only if it carries a VAPID signature, which
Telegram does not send, so the gateway signs on its behalf.

```
$ aesgcm-proxy --generate-vapid
VAPID_PRIVATE_KEY=<base64url private key>
public key (paste into the app): <base64url public key>
```

(Without the Rust binary at hand, `node generate-vapid.mjs` from
`Gateways/CloudflareWorker/` in a checkout of the main repository mints the same
kind of pair, using only Node.)

Put `VAPID_PRIVATE_KEY` in the environment of the service (the systemd unit
reads it from an `EnvironmentFile`, the Quadlet unit passes it through), and the
public key into _Notifications and Sounds_, right below the gateway URL. The
gateway URL and the public key only work as a pair: a gateway that does not hold
the matching private half signs with a key FCM does not know and every push is
rejected, so change both together or leave both alone.

Leave the variable unset and `/fcm` answers 503 while every other route keeps
working. A malformed value aborts startup.

## Python (reference)

The Python gateway is a single self-contained script run with
[uv](https://docs.astral.sh/uv/) (its dependencies are declared inline, so no
manual `pip install` is needed). It binds `127.0.0.1:8000` by default:

```
$ mkdir -p aesgcm-proxy
$ cd aesgcm-proxy
$ wget https://raw.githubusercontent.com/Mercurygram/Mercurygram/Mercurygram/Gateways/Python/gateway.py
$ uv run gateway.py
```

Run options (`uv run gateway.py --help`): `--host`, `--port`, `--uds` (bind a
UNIX socket instead of host:port), `--log-level`.

## Reverse proxy (nginx)

Point nginx (or your reverse proxy) at the loopback port the gateway listens on
(`8001` for the Rust container, `8000` for Python). The same block serves the
`/fcm/` route, which uses the same two methods:

```
server {
  listen 80;
  listen [::]:80;
  server_name your_host_or_ip;

  location / {
    limit_except PUT POST {
        deny all;
    }

    proxy_pass http://127.0.0.1:8001;
    proxy_http_version 1.1;
  }
}
```

Test it by setting `http://your_host_or_ip/` as the _UnifiedPush PUT to POST
gateway_ in Mercurygram settings. For the Python script, use systemd (or your
init system) to keep it running; the Rust container is managed by
podman/systemd as usual.
