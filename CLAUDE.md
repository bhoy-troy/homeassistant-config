# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Dockerized Home Assistant stack on Ubuntu with Docker, exposed via **Cloudflare Tunnel** (replaces Traefik). Ansible playbook provisions the server and deploys the stack. Tailscale provides private VPN access.

## Services

| Service | IP | Port | Public hostname (Cloudflare) |
|---|---|---|---|
| **cloudflared** | .2 | — | Tunnel connector |
| **adguard** | .12 | 5380→53 (DNS), 3000 (web) | — |
| **mariadb** | .11 | 3306 | — |
| **homeassistant** | .100 | 8123 | `hass.james-troy.com` |
| **jellyfin** | .101 | 8096 | `jellyfin.james-troy.com` |
| **plex** | .102 | 32400 | `plex.james-troy.com` |
| **sonarr** | .103 | 8989 | `sonarr.james-troy.com` |
| **transmission** | .104 | 9091 | `transmission.james-troy.com` |
| **uptime-kuma** | .105 | 3001 | `uptime.james-troy.com` |
| **threadfin** | .107 | 34400 | — |
| **radarr** | .108 | 7878 | `radarr.james-troy.com` |
| **portainer** | .109 | 9000 | `portainer.james-troy.com` |
| **jellyseerr** | .110 | 5055 | `jellyseerr.james-troy.com` |
| **crowdsec** | .3 | 8080 (LAPI) | — |
| **tailscale** | host network | — | — |

All IPs in 172.16.166.x on `hass_network` bridge (172.16.166.0/24).

## Key Files

- `docker-compose.yml` — all service definitions, network, volumes
- `config/configuration.yaml` — HA config; split config (`!include`) for automations, scripts, scenes
- `config/secrets.yaml` — pulls values from env vars via `!env_var` directive
- `.env` — runtime secrets and paths (gitignored); copy from `sample.env`
- `config/.storage/` — HA internal state, gitignored except `core.config`
- `ansible/` — server provisioning playbook and roles

## Environment Variables

All defined in `.env`. See `sample.env` for the full list with comments. Key groups:

- **CLOUDFLARE_TUNNEL_TOKEN** — from Cloudflare Zero Trust dashboard
- **MYSQL_\*/HASS_DB_\*** — MariaDB credentials and connection string
- **MQTT_\*** — CloudAMQP/LavinMQ broker credentials
- **JELLYFIN_MEDIA_PATH, PLEX_MEDIA_PATH, PLEX_CLAIM** — media paths
- **SONARR_\*/RADARR_\*/TRANSMISSION_\*** — download paths and credentials (must share same downloads directory)
- **TAILSCALE_AUTHKEY, TAILSCALE_EXTRA_ARGS** — VPN auth
- **BACKBLAZE_\*** — B2 backup credentials
- **HEALTHCHECKS_PING_URL** — backup monitoring ping
- **NTFY_TOPIC** — push notification topic
- **LOCAL_USER/LOCAL_GROUP** — PUID/PGID for container permissions

## Common Commands

```bash
# Docker
docker compose up -d                      # start stack
docker compose down                       # stop stack
docker compose logs -f <service>          # tail logs
docker compose restart homeassistant      # restart after config changes

# DB
docker exec -it mariadb mysql -u root -p
docker exec mariadb mysqldump -u root -p${MYSQL_ROOT_PASSWORD} ${HASS_DB_NAME} > backup.sql

# Ansible (from ansible/ directory)
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml --ask-vault-pass              # full deploy
ansible-playbook site.yml --tags docker                 # single role
ansible-playbook site.yml --check                       # dry run
```

## Architecture

- **Cloudflare Tunnel** (`cloudflared`) connects outbound to Cloudflare edge — no inbound ports needed for public access. Routing configured in Cloudflare Zero Trust dashboard (dashboard-managed tunnel).
- **Cloudflare Access** provides auth at the edge (email OTP, SSO) — configured in Zero Trust dashboard, no app-side changes needed.
- **Tailscale** runs in host network mode for private VPN access to all services.
- **HA recorder** uses MariaDB via `!secret recorder_db_url` → `!env_var HASS_DB_CONNECTION`
- **MQTT** connects to external CloudAMQP LavinMQ instance; discovery enabled with prefix `homeassistant`
- **Sonarr/Radarr ↔ Transmission**: all mount the same downloads path; Radarr handles movies, Sonarr handles TV
- **Jellyseerr** provides a request UI for Jellyfin users → routes to Sonarr/Radarr
- **Portainer** manages Docker via web UI (read-only socket access)
- **CrowdSec** reads host and container logs for intrusion detection; needs a bouncer configured separately (firewall or Cloudflare)
- **Uptime Kuma** monitors all services internally; can alert via ntfy.sh
- **Backups**: daily cron (3am) dumps MariaDB + tars config → uploads to Backblaze B2, pings Healthchecks.io

## Ansible Roles

| Role | Purpose |
|---|---|
| `common` | apt packages, UFW firewall, timezone |
| `docker` | Docker CE + compose plugin from official apt repo |
| `tailscale` | Install + join tailnet |
| `deploy` | Copy compose files, template .env from vault, `docker compose up` |
| `apt` | dpkg repair, apt upgrade, extra packages |
| `storage` | Partition, format and mount HDD at /srv/storage |
| `backup` | Backblaze B2 CLI, backup script, cron job |

Secrets stored in `ansible/group_vars/all/vault.yml` (ansible-vault encrypted). See `vault.yml.example` for the template.
