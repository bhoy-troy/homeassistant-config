# Home Server

Dockerized home server stack with Home Assistant, media servers, and monitoring. Exposed publicly via Cloudflare Tunnel with Cloudflare Access authentication. Private access via Tailscale VPN. Provisioned by Ansible.

## Architecture

```
Internet
  │
  ▼
Cloudflare Edge (TLS + Access auth)
  │
  ▼ Cloudflare Tunnel (outbound only, no open ports)
  │
┌─┴──────────────────────────────────────────────────┐
│  Ubuntu Home Server (172.16.166.0/24)              │
│                                                    │
│  cloudflared ─── Home Assistant ─── MariaDB        │
│       │          Jellyfin    Plex                   │
│       │          Sonarr      Transmission           │
│       │          AdGuard Home                       │
│       │          Uptime Kuma                        │
│                                                    │
│  Tailscale (host network, private VPN access)      │
└────────────────────────────────────────────────────┘
         │
         ▼
  External Services:
    CloudAMQP (MQTT)
    Backblaze B2 (backups)
    Healthchecks.io (monitoring)
    ntfy.sh (notifications)
```

## Services

| Service | Local Port | Public URL | Purpose |
|---|---|---|---|
| Home Assistant | 8123 | `hass.james-troy.com` | Home automation |
| Jellyfin | 8096 | `jellyfin.james-troy.com` | Media server |
| Plex | 32400 | `plex.james-troy.com` | Media server |
| Sonarr | 8989 | `sonarr.james-troy.com` | TV show management |
| Transmission | 9091 | `transmission.james-troy.com` | BitTorrent client |
| Uptime Kuma | 3001 | `uptime.james-troy.com` | Status page + monitoring |
| AdGuard Home | 3000 | — | DNS ad blocking |
| MariaDB | 3306 | — | Database |
| Tailscale | — | — | VPN mesh network |

## Prerequisites

- Ubuntu server (22.04+) with SSH access
- Domain on Cloudflare (`james-troy.com`)
- Accounts: [Cloudflare](https://dash.cloudflare.com), [Tailscale](https://tailscale.com), [CloudAMQP](https://www.cloudamqp.com), [Backblaze B2](https://www.backblaze.com/b2), [Healthchecks.io](https://healthchecks.io)
- Ansible installed on your local machine

## Quick Start

### 1. Cloudflare Tunnel Setup

1. Go to [Cloudflare Zero Trust](https://one.dash.cloudflare.com) → Networks → Tunnels → Create
2. Choose "Cloudflared" as the connector
3. Copy the tunnel token
4. Add public hostnames:

   | Subdomain | Domain | Service |
   |---|---|---|
   | `hass` | `james-troy.com` | `http://home-assistant:8123` |
   | `jellyfin` | `james-troy.com` | `http://jellyfin:8096` |
   | `plex` | `james-troy.com` | `http://plex:32400` |
   | `sonarr` | `james-troy.com` | `http://sonarr:8989` |
   | `transmission` | `james-troy.com` | `http://transmission:9091` |
   | `uptime` | `james-troy.com` | `http://uptime-kuma:3001` |

### 2. Cloudflare Access (Authentication)

1. In Zero Trust → Access → Applications → Add
2. Create a self-hosted application for `*.james-troy.com`
3. Add a policy: Allow → Emails → your email(s)
4. Users will get a one-time PIN via email to authenticate

### 3. Deploy with Ansible

```bash
cd ansible

# Install required collections
ansible-galaxy collection install -r requirements.yml

# Create vault file from template
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
# Edit with your actual secrets
ansible-vault encrypt group_vars/all/vault.yml

# Update inventory with your server IP
vim inventory/hosts.yml

# Deploy
ansible-playbook site.yml --ask-vault-pass
```

To run specific roles:

```bash
ansible-playbook site.yml --tags docker --ask-vault-pass
ansible-playbook site.yml --tags deploy --ask-vault-pass
ansible-playbook site.yml --tags backup --ask-vault-pass
```

### 4. Manual Deploy (without Ansible)

```bash
# On the server
cp sample.env .env
vim .env  # fill in your values

docker compose up -d
```

## Access Patterns

| Method | Use case | URL pattern |
|---|---|---|
| **Cloudflare** | Public/remote access | `https://hass.james-troy.com` |
| **Tailscale** | Private VPN access | `http://homeserver:8123` or `https://homeserver.TAILNET.ts.net:8123` |
| **Local** | On the server | `http://localhost:8123` |

## Backups

Automated daily at 3am via cron (deployed by Ansible `backup` role):

1. Dumps MariaDB database
2. Archives HA config directory
3. Uploads to Backblaze B2
4. Pings Healthchecks.io on success
5. Cleans up local backups older than 30 days

Manual backup:

```bash
docker exec mariadb mysqldump -u root -p${MYSQL_ROOT_PASSWORD} ${HASS_DB_NAME} > backup.sql
```

## Monitoring

- **Uptime Kuma** (self-hosted): monitors all services, status page at port 3001
- **Healthchecks.io**: monitors backup cron job, alerts if backup fails to run
- **ntfy.sh**: push notifications from HA automations (configure in HA as a [REST notification](https://www.home-assistant.io/integrations/notify.rest/))

## External Services

| Service | Purpose | Free Tier |
|---|---|---|
| [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) | Reverse proxy + TLS | Unlimited |
| [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/policies/access/) | Authentication (email OTP) | 50 users |
| [CloudAMQP](https://www.cloudamqp.com) | MQTT broker (LavinMQ) | Already configured |
| [Backblaze B2](https://www.backblaze.com/b2) | Offsite backups | 10 GB free |
| [Healthchecks.io](https://healthchecks.io) | Cron job monitoring | 20 checks free |
| [ntfy.sh](https://ntfy.sh) | Push notifications | Free (public instance) |

## Environment Variables

See [`sample.env`](sample.env) for the full list with setup instructions for each variable.

## Project Structure

```
├── docker-compose.yml          # All service definitions
├── sample.env                  # Environment variable template
├── config/
│   ├── configuration.yaml      # Home Assistant config
│   ├── automations.yaml        # HA automations
│   ├── scripts.yaml            # HA scripts
│   ├── scenes.yaml             # HA scenes
│   ├── secrets.yaml            # Secrets (env var references)
│   └── blueprints/             # HA blueprint automations
├── ansible/
│   ├── site.yml                # Main playbook
│   ├── ansible.cfg             # Ansible config
│   ├── requirements.yml        # Galaxy collections
│   ├── inventory/hosts.yml     # Server inventory
│   ├── group_vars/all/
│   │   ├── main.yml            # Non-secret vars
│   │   └── vault.yml.example   # Vault template
│   └── roles/
│       ├── common/             # Base packages, UFW, timezone
│       ├── docker/             # Docker CE install
│       ├── tailscale/          # Tailscale install + join
│       ├── deploy/             # Deploy compose stack
│       └── backup/             # B2 backups + cron
└── CLAUDE.md                   # Claude Code context
```

## Data Directories

Create before first run:

```bash
mkdir -p data/downloads data/media data/tv data/watch
```
