<h1 align="center">Traefik reverse proxy and Talk High Performance Backend (HPB)</h1>

> [!NOTE]
> This how-to is **provided as-is** and is not supported by the Nextcloud snap team. It describes one working setup; adapt names, addresses and paths to yours.

This page shows how to:

1. Put the Nextcloud snap behind [Traefik](https://doc.traefik.io/traefik/) with Traefik terminating HTTPS (Let's Encrypt).
2. Run the Nextcloud Talk High Performance Backend (signaling, Janus and TURN) in Docker using the Nextcloud AIO `aio-talk` image, published through the same Traefik.
3. Configure Talk to use it, and verify that calls work from outside your network.

It also lists the mistakes that most often make an HPB setup look "almost working". See [Troubleshooting](#troubleshooting).

**Tested with:** Nextcloud snap 34.0.4, Talk 24.0.6, Traefik 3.7, `ghcr.io/nextcloud-releases/aio-talk:latest` (signaling 2.1.1, Janus 1.4.1, eturnal 1.12.3).

**Related pages:** [Putting the snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy) · [How to configure Talk HPB with Docker](https://github.com/nextcloud-snap/nextcloud-snap/wiki/How-to-configure-talk-HPB-with-Docker) · [Port configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Port-configuration)

----

## Example layout

All names and addresses on this page are placeholders:

| Placeholder | Meaning |
|---|---|
| `cloud.example.com` | Nextcloud hostname |
| `signal.example.com` | Talk signaling / TURN hostname |
| `203.0.113.10` | Your public IPv4 address |
| `192.168.1.20` | LAN host running the Nextcloud snap |
| `192.168.1.30` | LAN host running Traefik **and** the HPB container |

```mermaid
flowchart LR
    C[Browsers / Talk apps] -->|443 / 80| R[Router / firewall<br>203.0.113.10]
    C -->|3478 TCP+UDP| R
    R -->|80, 443| T[Traefik<br>192.168.1.30]
    R -->|3478 TCP+UDP| H[aio-talk container<br>192.168.1.30]
    T -->|cloud.example.com<br>http://192.168.1.20:80| N[Nextcloud snap<br>192.168.1.20]
    T -->|signal.example.com<br>http://127.0.0.1:8081| H
    H -->|backend checks<br>https://cloud.example.com| T
```

Traefik and the HPB can run on the same machine as the snap. In that case, move the snap off ports 80/443 first (`sudo snap set nextcloud ports.http=81 ports.https=0`) and point Traefik at `http://127.0.0.1:81` instead.

## Prerequisites

* DNS `A` records for `cloud.example.com` and `signal.example.com` pointing to your public IP.
* Docker with the compose plugin on the HPB host.
* Router/firewall port forwards (see [Firewall / port forwarding](#firewall--port-forwarding)).

----

# Part 1: Nextcloud snap behind Traefik

## Nextcloud snap

Traefik terminates TLS, so the snap only serves plain HTTP on the LAN. Do **not** run `nextcloud.enable-https` on the snap in this setup.

```bash
# Snap listens on HTTP only (HTTPS disabled)
sudo snap set nextcloud ports.http=80 ports.https=0
```

Tell Nextcloud it is behind a proxy, which address the proxy has, and what its public URL is:

```bash
sudo nextcloud.occ config:system:set trusted_proxies 0 --value="192.168.1.30"
sudo nextcloud.occ config:system:set overwriteprotocol --value="https"
sudo nextcloud.occ config:system:set overwritehost --value="cloud.example.com"
sudo nextcloud.occ config:system:set overwrite.cli.url --value="https://cloud.example.com"
sudo nextcloud.occ config:system:set trusted_domains 1 --value="cloud.example.com"
```

## Traefik static configuration

`traefik.yml` (or `traefik.yaml`):

```yaml
global:
  checkNewVersion: false
  sendAnonymousUsage: false

log:
  level: INFO

api:
  dashboard: true
  insecure: false        # the dashboard is published by a router below, LAN only

entryPoints:
  traefik:
    address: :8080       # dashboard / API
  web:
    address: :80
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
          permanent: true
  websecure:
    address: :443
    http:
      tls:
        certResolver: letsencrypt

providers:
  file:
    directory: /etc/traefik/conf.d    # see the note for the Traefik snap below
    watch: true

certificatesResolvers:
  letsencrypt:
    acme:
      email: admin@example.com
      storage: /etc/traefik/acme.json
      httpChallenge:
        entryPoint: web
```

> [!IMPORTANT]
> **Using the Traefik snap?** Keep everything under `/var/snap/traefik/common/` (for example `providers.file.directory: /var/snap/traefik/common/conf.d`). Revision directories such as `/var/snap/traefik/current/` and `/var/snap/traefik/<revision>/` are versioned per snap revision. Having config files in both `common/` and a revision directory makes it easy to edit files that Traefik never reads. Check which directory your `traefik.yml` actually points at.

## Traefik dynamic configuration

Files in the provider directory are picked up automatically (`watch: true`).

`conf.d/05-lan-only.yml`: a reusable LAN allow-list:

```yaml
http:
  middlewares:
    lan-only:
      ipAllowList:
        sourceRange:
          - 192.168.1.0/24
```

`conf.d/10-nextcloud.yml`:

```yaml
http:
  routers:
    nextcloud:
      rule: Host(`cloud.example.com`)
      entryPoints:
        - websecure
      service: nextcloud-svc
      tls:
        certResolver: letsencrypt
      middlewares:
        - nextcloud-hsts
        - nextcloud-dav-redirect

  services:
    nextcloud-svc:
      loadBalancer:
        servers:
          - url: http://192.168.1.20:80

  middlewares:
    # Nextcloud already sends its own security headers (X-Frame-Options,
    # X-Content-Type-Options, Referrer-Policy, ...). Only add HSTS here;
    # overriding the others (e.g. frameDeny) can break embedded apps.
    nextcloud-hsts:
      headers:
        stsSeconds: 31536000
        stsIncludeSubdomains: true
        stsPreload: true
    # CalDAV/CardDAV discovery: redirect straight to https instead of
    # letting the snap answer with an http:// Location.
    nextcloud-dav-redirect:
      redirectRegex:
        regex: "^https://(.*)/.well-known/(card|cal)dav"
        replacement: "https://${1}/remote.php/dav/"
        permanent: true
```

`conf.d/60-dashboard.yml` (optional): the Traefik dashboard at `http://192.168.1.30:8080/dashboard/`, reachable from the LAN only:

```yaml
http:
  routers:
    dashboard:
      rule: PathPrefix(`/api`) || PathPrefix(`/dashboard`)
      entryPoints:
        - traefik
      service: api@internal
      middlewares:
        - lan-only
```

At this point `https://cloud.example.com` should load Nextcloud with a valid certificate.

----

# Part 2: Talk High Performance Backend

The `aio-talk` image bundles everything Talk needs for an HPB: the signaling server (port **8081** inside the container), the Janus media server, NATS and the eturnal TURN server (port `TALK_PORT`, **3478**). See [How to configure Talk HPB with Docker](https://github.com/nextcloud-snap/nextcloud-snap/wiki/How-to-configure-talk-HPB-with-Docker) for background on the components.

## Generate secrets

Create three separate secrets:

```bash
mkdir -p ~/talk-hpb && cd ~/talk-hpb
umask 077
printf "SIGNALING_SECRET=%s\nTURN_SECRET=%s\nINTERNAL_SECRET=%s\n" \
  "$(openssl rand -hex 32)" "$(openssl rand -hex 32)" "$(openssl rand -hex 32)" > .env
```

Keep `.env` private (mode 600). You will need `SIGNALING_SECRET` and `TURN_SECRET` again when configuring Talk.

## Docker compose

`~/talk-hpb/compose.yaml`:

```yaml
services:
  talk_hpb:
    image: ghcr.io/nextcloud-releases/aio-talk:latest
    container_name: talk_hpb
    init: true
    restart: unless-stopped
    ports:
      - "127.0.0.1:8081:8081"   # signaling: only the local Traefik can reach it
      - "3478:3478/tcp"         # TURN
      - "3478:3478/udp"
    env_file: .env              # SIGNALING_SECRET, TURN_SECRET, INTERNAL_SECRET
    environment:
      - NC_DOMAIN=cloud.example.com     # must match Nextcloud's hostname exactly
      - TALK_HOST=signal.example.com
      - TALK_PORT=3478
      - TZ=Etc/UTC
```

```bash
cd ~/talk-hpb && docker compose up -d
docker ps --filter name=talk_hpb      # wait for "(healthy)"
curl -s http://127.0.0.1:8081/api/v1/welcome
# {"nextcloud-spreed-signaling":"Welcome","version":"..."}
```

> [!NOTE]
> These are the variables the image actually reads: `NC_DOMAIN`, `TALK_HOST`, `TALK_PORT`, `TURN_SECRET`, `SIGNALING_SECRET` and `INTERNAL_SECRET` (all required), plus optional ones such as `TURN_DOMAIN`, `TALK_MAX_STREAM_BITRATE`, `TALK_MAX_SCREEN_BITRATE` and `SKIP_CERT_VERIFY`. Variables that appear in some guides, such as `NEXTCLOUD_URL`, `HPB_SECRET`, `TURN_EXTERNAL_IP`, `TALK_MODE` or `PUBLIC_WSS_URL`, are **ignored**. You can check with:
> ```bash
> docker run --rm --entrypoint cat ghcr.io/nextcloud-releases/aio-talk:latest /start.sh
> ```

If the host already runs a standalone `coturn` on 3478, stop it (`sudo systemctl disable --now coturn`). The container brings its own TURN server, and running two TURN servers with different secrets is a common source of failed calls.

## Traefik route for signaling

`conf.d/30-signaling.yml`: send the **whole host** to the signaling server, with no path rules:

```yaml
http:
  routers:
    signaling:
      rule: Host(`signal.example.com`)
      entryPoints:
        - websecure
      service: signaling
      tls:
        certResolver: letsencrypt

  services:
    signaling:
      loadBalancer:
        servers:
          - url: http://127.0.0.1:8081
```

WebSockets work through Traefik without extra settings. Clients use `wss://signal.example.com/spreed`, and Nextcloud calls `https://signal.example.com/api/v1/...`. Both are covered by the host rule.

![Traefik dashboard: Nextcloud, signaling and dashboard routers enabled](https://gist.githubusercontent.com/kz6fittycent/9e04e42b438ddd0246a7ea0186980c0b/raw/traefik-routers.png)

## Firewall / port forwarding

On your router or firewall, forward these ports from the public (WAN) address:

| Protocol | Public port | Forward to | Purpose |
|---|---|---|---|
| TCP | 80 | `192.168.1.30:80` | HTTP → HTTPS redirect, Let's Encrypt HTTP challenge |
| TCP | 443 | `192.168.1.30:443` | Nextcloud and signaling (Traefik) |
| TCP | 3478 | `192.168.1.30:3478` | TURN |
| UDP | 3478 | `192.168.1.30:3478` | TURN (preferred by clients, don't skip it) |

Port 8081 is **not** forwarded; only Traefik talks to it.

## LAN clients and hairpin NAT

Clients on your own LAN resolve `signal.example.com` to your **public** IP. Many routers don't fully support NAT loopback ("hairpin NAT") for forwarded ports. The packets reach the HPB host, but the replies go straight back to the client and are dropped. Signaling over 443 may still work, but TURN on 3478 fails, so calls between LAN devices break.

Fix it with split DNS. On your local DNS server (Pi-hole, router DNS, `/etc/hosts`, ...), resolve the hostnames to the proxy's LAN address:

```
192.168.1.30 signal.example.com
192.168.1.30 cloud.example.com
```

Traefik serves the same valid certificate on the LAN, so nothing else changes.

> [!TIP]
> Forwarding rules that only match traffic arriving from the WAN can't be tested from inside your LAN. To test 3478 and 443 the way the internet sees them, use a phone on mobile data (Wi-Fi off).

## Configure Talk

Configure Talk with `occ` (or in **Administration settings → Talk**). Use the secrets from `.env`:

```bash
# High-performance backend (signaling)
sudo nextcloud.occ talk:signaling:add --verify https://signal.example.com "<SIGNALING_SECRET>"

# TURN and STUN on the public hostname (not a LAN IP)
sudo nextcloud.occ talk:turn:add --secret="<TURN_SECRET>" turn signal.example.com:3478 udp,tcp
sudo nextcloud.occ talk:stun:add signal.example.com:3478

# Check
sudo nextcloud.occ talk:signaling:list
sudo nextcloud.occ talk:turn:list
sudo nextcloud.occ talk:stun:list
```

> [!WARNING]
> Signaling servers configured in `config.php` (for example a `'spreed' => ['signaling_servers' => ...]` block) are **ignored** by Talk. Talk only uses its app settings, which you set with `occ talk:signaling:add` or the admin page. If `occ talk:signaling:list` shows `"servers":[]`, Talk is still using its built-in signaling, whatever `config.php` says.

In **Administration settings → Talk**, the High-performance backend section should show the running signaling server version, the Nextcloud/WebSocket URLs and its feature list. A yellow *"Server does not support all features of this Talk version"* warning only means that your Talk app is newer than the signaling server in the image. Calls still work. A red error means the backend can't be reached or the secret is wrong.

![Talk admin settings: STUN and TURN servers](https://gist.githubusercontent.com/kz6fittycent/9e04e42b438ddd0246a7ea0186980c0b/raw/talk-stun-turn.png)

![Talk admin settings: High-performance backend connected](https://gist.githubusercontent.com/kz6fittycent/9e04e42b438ddd0246a7ea0186980c0b/raw/talk-hpb-ok.png)

## Verify

```bash
# 1. Signaling over HTTPS through Traefik
curl -s https://signal.example.com/api/v1/welcome

# 2. WebSocket upgrade (expect 101)
curl -s -o /dev/null -w '%{http_code}\n' --http1.1 \
  -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
  https://signal.example.com/spreed

# 3. TURN/STUN answers. Run this on a machine OTHER than the HPB host;
#    turnutils_stunclient ships with the coturn package (sudo apt install coturn,
#    then sudo systemctl disable --now coturn so it doesn't start a TURN server)
turnutils_stunclient -p 3478 signal.example.com
```

![Verification output](https://gist.githubusercontent.com/kz6fittycent/9e04e42b438ddd0246a7ea0186980c0b/raw/verify-terminal.png)

Finally, make a test call between a device on your Wi-Fi and a phone on **mobile data**. That's the case that needs both the HPB and TURN.

----

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Talk works for small calls but the HPB is "not used" | Signaling server list is empty (configured in `config.php` only) | `occ talk:signaling:add ...` and check with `occ talk:signaling:list` |
| `https://signal.example.com/api/v1/welcome` returns **404** | Path-based routing (e.g. only `/standalone-signaling/` and `/spreed` routed) doesn't match the URL configured in Talk | Route the whole host, as above, and configure Talk with `https://signal.example.com` |
| **502 Bad Gateway** on the signaling host | Port 8081 not published, wrong host/port in the Traefik service, or the container isn't running | `docker ps`; `curl http://127.0.0.1:8081/api/v1/welcome` on the proxy host |
| Signaling **403** / "backend not allowed" | `NC_DOMAIN` doesn't match Nextcloud's hostname, or `SIGNALING_SECRET` differs between container and Talk | Set `NC_DOMAIN=cloud.example.com` exactly; re-add the signaling server with the secret from `.env` |
| Container ignores your settings | Using variables the image doesn't read (`NEXTCLOUD_URL`, `HPB_SECRET`, `TURN_EXTERNAL_IP`, ...) | Use only the variables listed above |
| Calls connect on the LAN but fail from mobile data | TURN advertised as a LAN IP, 3478 not forwarded (often UDP missing), or TURN secret mismatch | TURN/STUN on `signal.example.com:3478`; forward TCP **and** UDP 3478; one TURN server, one secret |
| Calls fail between devices on the LAN | Hairpin NAT | Split DNS (see above) |
| Mobile app: *"Calling is not supported because end-to-end encryption is enabled on this server"* | `call_end_to_end_encryption` is enabled. It only takes effect once an HPB is configured, so it can appear "out of nowhere" after setting one up. Some clients don't support it yet | `sudo nextcloud.occ config:app:set spreed call_end_to_end_encryption --value=0` (or enable it again once all your clients support it) |
| Admin page: *"Warning: Running version: ...; Server does not support all features of this Talk version, missing features: ..."* | The Talk app is newer than the signaling server bundled in `aio-talk` | Harmless for calls. Pull a newer image later (`docker compose pull && docker compose up -d`) |
| Traefik config changes have no effect (Traefik snap) | Editing files in a directory Traefik doesn't read (`common/` vs revision directory) | Check `providers.file.directory` in the static config; keep everything in `/var/snap/traefik/common/` |

Useful logs:

```bash
docker logs talk_hpb --since 10m
sudo nextcloud.occ log:tail          # or /var/snap/nextcloud/current/logs/nextcloud.log
```

----

## References

* [Nextcloud Talk documentation: HPB](https://nextcloud-talk.readthedocs.io/en/latest/quick-install/)
* [Nextcloud Talk documentation: TURN](https://nextcloud-talk.readthedocs.io/en/latest/TURN/)
* [Nextcloud AIO Talk container (Dockerfile, start.sh)](https://github.com/nextcloud/all-in-one/tree/main/Containers/talk)
* [strukturag/nextcloud-spreed-signaling](https://github.com/strukturag/nextcloud-spreed-signaling)
* [Nextcloud reverse proxy documentation](https://docs.nextcloud.com/server/stable/admin_manual/configuration_server/reverse_proxy_configuration.html)
* [Traefik documentation](https://doc.traefik.io/traefik/)

