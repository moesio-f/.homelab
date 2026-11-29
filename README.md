# Local Media Server

This repository contains a simple template for a personal media server with streaming support.

## Setup and Run

- Initialize applications with `docker compose up -d`;
- Configure system-wide mounts for `media` and `torrent` directories;
    - `config`, `cache` and `theme` directories are automatically managed by each application;
- Allow network traffic for each application;
    - Jellyfin: `8096/HTTP`, `8920/HTTPS`
    - Radarr: `7878/HTTP`
    - Sonarr: `8989/HTTP`
    - Prowlar: `9696/HTTP`
    - qBittorrent: `3344/HTTP`
    - Bazarr: `6767/HTTP`
    - Seerr: `5055/HTTP`
    - ntfy: `2586/HTTP`
    - Open WebUI: `8080/HTTP`
- Access each application web-interfaces and configure them accordingly;

## Detailed Setup Guide

### Overview
This repository contains a Docker Compose configuration for setting up a Jellyfin media server with torrent integration.

### Included Services

- **Caddy** - Reverse proxy and automatic HTTPS via Let's Encrypt
- **Jellyfin** - Media server application
- **qBittorrent** - Torrent client for downloading content
- **Prowlarr** - Indexer search aggregator
- **Radarr** - Movie management
- **Sonarr** - TV show management
- **Bazarr** - Subtitle management
- **Seerr** - Request management and discovery UI for Jellyfin (the Jellyseerr successor)
- **Open WebUI** - LLM chat interface for the household, using external OpenAI-compatible APIs (OpenRouter)
- **ntfy** - Self-hosted push notifications over HTTP (web and mobile apps)
- **cloudflare-ddns** - Keeps a Cloudflare DNS record pointed at this host's current public IP

### Attaching Services from Other Repositories

All services run on a shared Docker network named `homelab`, created by this stack.
To plug a container from another repository into it, declare the network as external
in that repository's `docker-compose.yaml`:

```yaml
services:
  my-service:
    image: my/image
    networks:
      - homelab

networks:
  homelab:
    external: true
```

Start this stack first so the network exists, then bring the other stack up as usual.
Containers reach each other by service/container name (e.g. `http://jellyfin:8096`),
so a plugged-in service can be reverse-proxied by adding a block to the `Caddyfile`:

```
my-service.example.com {
    reverse_proxy my-service:8080
}
```

### Environment Variables

Configure the following variables in your `.env` file:

| Variable | Description | Default |
|----------|-------------|---------|
| `JELLYFIN_DOMAIN` | Domain name for automatic HTTPS | — |
| `SEERR_DOMAIN` | Public hostname for Seerr, e.g. `requests.example.com` (also used by Caddy) | — |
| `ACME_EMAIL` | Email for Let's Encrypt notifications | — |
| `MEDIA_PATH` | Path to Jellyfin media collection | — |
| `MEDIA_2_PATH` | Path to secondary media collection | — |
| `TORRENTS_PATH` | Path for downloaded torrents | — |
| `PUID` | User ID for containers | 1001 |
| `PGID` | Group ID for containers | 1001 |
| `TZ` | Timezone | America/Fortaleza |
| `LAN_IP` | Host IP that published ports bind to (required, keeps LAN services off `0.0.0.0`) | — |
| `OPENROUTER_API_KEY` | API key for OpenRouter, used by Open WebUI to reach models | — |
| `WEBUI_ADMIN_EMAIL` | Email for the Open WebUI admin account (bootstrap on first start only) | — |
| `WEBUI_ADMIN_PASSWORD` | Password for the Open WebUI admin account (bootstrap on first start only) | — |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token with `Zone:DNS:Edit` and `Zone:Zone:Read` (used by `cloudflare-ddns` and Caddy's DNS-01 challenge) | — |
| `CLOUDFLARE_ZONE_ID` | Zone ID that owns the record(s) to update | — |
| `CLOUDFLARE_RECORD_NAME` | Comma-separated record name(s), e.g. `home.example.com` | — |
| `CLOUDFLARE_RECORD_TYPE` | Record type to manage (`A` or `AAAA`) | A |
| `CLOUDFLARE_TTL` | TTL applied to managed records | 300 |
| `CLOUDFLARE_PROXIED` | Whether managed records are proxied through Cloudflare | false |
| `CF_DDNS_INTERVAL_SECONDS` | Seconds between public IP checks | 300 |
| `NTFY_DOMAIN` | Public hostname for ntfy, e.g. `ntfy.example.com` (also used by Caddy) | — |

### Quick Start

```bash
# Copy environment file template (if provided) and Caddy
cp env.example .env
cp Caddyfile.example Caddyfile

# Edit .env with your values
nvim .env  # or use your preferred editor
nvim Caddyfile

# Start all services (builds the custom Caddy image)
docker-compose up -d --build

# Check status
docker-compose ps
```

### Access Services

- Jellyfin Web UI: `https://your.domain.com` (via Caddy)
- qBittorrent Web UI: `http://<LAN_IP>:3344`
- Prowlarr: `http://<LAN_IP>:9696`
- Radarr: `http://<LAN_IP>:7878`
- Sonarr: `http://<LAN_IP>:8989`
- Bazarr: `http://<LAN_IP>:6767`
- Seerr: `https://<SEERR_DOMAIN>` (or `http://<LAN_IP>:5055`)
- ntfy: `http://<LAN_IP>:2586` (or `https://<NTFY_DOMAIN>`)
- Open WebUI: `http://<LAN_IP>:8080`

`<LAN_IP>` is the value set in `.env`. These ports are bound to that IP only: `localhost`/`127.0.0.1` on the host won't reach them; use the LAN IP directly (or an SSH tunnel to it). Caddy's `80`/`443` remain on all interfaces since they serve the public domain.

### Requests (Seerr)

Seerr runs as UID 1000, so create its config directory before the first start:

```bash
mkdir -p config/seerr
sudo chown -R 1000:1000 config/seerr
```

Set `SEERR_DOMAIN` in `.env` and add it to `CLOUDFLARE_RECORD_NAME` (comma-separated) so Caddy can serve it publicly with automatic HTTPS. Open `http://<LAN_IP>:5055` (or `https://<SEERR_DOMAIN>`), sign in with Jellyfin, then connect the apps by container name:

- Jellyfin: `http://jellyfin:8096`
- Radarr: `http://radarr:7878`
- Sonarr: `http://sonarr:8989`

Use the API keys from each app's Settings > General.

### Notifications (ntfy)

Set `NTFY_DOMAIN` in `.env`, point that hostname at this host (add it to `CLOUDFLARE_RECORD_NAME`, comma-separated), and add the `{$NTFY_DOMAIN}` block from `Caddyfile.example` to your `Caddyfile`. The server is private (`auth-default-access: deny-all`), so create a user and a token:

```bash
docker exec -it ntfy ntfy user add --role=admin homelab
docker exec -it ntfy ntfy token add homelab
```

Send a test and subscribe to the same topic in the ntfy app:

```bash
curl -H "Authorization: Bearer tk_..." -d "hello" https://ntfy.example.com/homelab
```

Radarr/Sonarr (Settings > Connect) and Seerr (Settings > Notifications) have native ntfy agents; use the same server URL, topic, and credentials or token.

### Stopping Services

```bash
docker-compose down
```

### Updating Services

```bash
docker-compose pull  # Update images
docker-compose up -d --remove-orphans --build  # --build picks up caddy/Dockerfile changes
```

### Directory Structure

```
.
├── Caddyfile           # Caddy reverse proxy configuration
├── caddy/              # Caddy image built with the Cloudflare DNS plugin
├── data/               # Persistent data for Caddy
├── config/             # Configuration files
│   ├── caddy/         # Caddy certificates and config
│   └── [service]/     # Each service's config folder
├── cache/              # Jellyfin cache
├── themes/             # qBittorrent themes
└── .env                # Environment variables
```

### Notes

- The `runtime: nvidia` directive on Jellyfin requires NVIDIA drivers installed on the host;
- Caddy automatically handles HTTPS with Let's Encrypt when a valid domain is configured, using the DNS-01 challenge (`acme_dns` global option) because the names are proxied through Cloudflare; that plugin is not in the stock image, so `caddy/Dockerfile` builds one with `caddy-dns/cloudflare`; rebuild with `docker compose up -d --build caddy` after changing it;
- The *arr apps use the same user/group IDs (PUID/PGID) for proper file permissions;
- Torrent downloads are stored in `$TORRENTS_PATH`, which should be mapped to `/torrents` inside containers;
- `cloudflare-ddns` uses the [cloudflare-python](https://github.com/cloudflare/cloudflare-python) SDK to check the host's public IP on an interval and update the configured DNS record(s) when it changes; create a scoped API token (Zone:DNS:Edit) rather than a Global API Key; `CLOUDFLARE_RECORD_NAME` accepts a comma-separated list, so it can manage the Jellyfin, Seerr and ntfy names;
- ntfy runs as root (its `config/ntfy` directory will be owned by root) and is private by default; the `docker exec` commands above create the first user and token, without which every publish/subscribe request is denied;
- Open WebUI: the admin account is created on first startup from `WEBUI_ADMIN_EMAIL`/`WEBUI_ADMIN_PASSWORD` (only when its database is empty), and signup then auto-disables; add household members from Admin Panel > Users, and leave those variables empty only if you accept that the first visitor claims the admin account;
- Open WebUI does not use PUID/PGID; its `config/open-webui` directory will be owned by root on the host;
