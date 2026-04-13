# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains a dockerized Home Assistant configuration with MariaDB as the database backend. The setup uses Docker Compose to orchestrate two services on a custom bridge network (172.16.166.0/24).

## Architecture

### Docker Services
- **traefik** (172.16.166.10:80/443): Traefik v2.10 reverse proxy
  - Dashboard: http://localhost:8080
  - Routes all web services via domain-based routing
  - Automatic service discovery via Docker labels
  - HTTP: port 80, HTTPS: port 443
- **adguard** (172.16.166.12:53): AdGuard Home DNS server
  - Web UI: http://localhost:3000 (initial setup), then port 80 internally
  - DNS: port 53 (TCP/UDP)
  - DNS-over-TLS: port 853
  - DNS-over-QUIC: port 784, 8853
  - DNSCrypt: port 5443
  - Network-wide ad blocking and DNS filtering
- **homeassistant** (172.16.166.100:8123): LinuxServer.io Home Assistant 2022.3.5 image
  - Config mounted from `./config` directory
  - Connects to MariaDB for recorder database
  - Timezone: Europe/Dublin
- **mariadb** (172.16.166.11:3306): MariaDB 10.7.3
  - Data persisted in named volume `hass-mariadb`
  - Accessible via hostname `mariadb.hass`
- **jellyfin** (172.16.166.101:8096): LinuxServer.io Jellyfin media server
  - Web UI: http://localhost:8096
  - HTTPS: port 8920
  - Media mounted from `JELLYFIN_MEDIA_PATH`
  - Config and cache in named volumes
- **plex** (172.16.166.102:32400): LinuxServer.io Plex media server
  - Web UI: http://localhost:32400/web
  - Media mounted from `PLEX_MEDIA_PATH`
  - Requires `PLEX_CLAIM` token for initial setup
  - Config in named volume, transcode temp in volume
- **sonarr** (172.16.166.103:8989): LinuxServer.io Sonarr TV show manager
  - Web UI: http://localhost:8989
  - Monitors, downloads, and organizes TV shows
  - Integrates with Transmission for downloads
  - TV shows at `SONARR_TV_PATH`, downloads at `SONARR_DOWNLOADS_PATH`
- **transmission** (172.16.166.104:9091): LinuxServer.io Transmission BitTorrent client
  - Web UI: http://localhost:9091
  - Downloads directory at `TRANSMISSION_DOWNLOADS_PATH`
  - Watch directory at `TRANSMISSION_WATCH_PATH` for auto-adding torrents
  - Torrent port: 51413 (TCP/UDP)
- **tailscale** (host network): Tailscale VPN mesh network
  - Runs in host network mode for proper VPN functionality
  - Requires `TAILSCALE_AUTHKEY` from Tailscale admin console
  - Optional: Configure as exit node with `--advertise-exit-node`

### Environment Configuration
The docker-compose.yml requires a `.env` file (gitignored) with these variables:

**Traefik:**
- `DOMAIN`: Base domain for service routing (e.g., `localhost` or `yourdomain.com`)

**Database:**
- `MYSQL_ROOT_PASSWORD`: MariaDB root password
- `HASS_DB_NAME`: Home Assistant database name
- `HASS_DB_USER`: Database user for Home Assistant
- `HASS_DB_PASSWORD`: Database password
- `HASS_DB_HOST`: Database host (typically `mariadb.hass`)
- `HASS_DB_CONNECTION`: MySQL connection string (constructed from above)

**MQTT (LavinMQ from CloudAMQP):**
- `MQTT_BROKER`: CloudAMQP host (e.g., `your-instance.cloudamqp.com`)
- `MQTT_PORT`: MQTT port (typically `1883` for non-TLS, `8883` for TLS)
- `MQTT_USERNAME`: CloudAMQP username
- `MQTT_PASSWORD`: CloudAMQP password

**Media Servers:**
- `JELLYFIN_MEDIA_PATH`: Absolute path to media directory for Jellyfin
- `PLEX_MEDIA_PATH`: Absolute path to media directory for Plex
- `PLEX_CLAIM`: Plex claim token from https://www.plex.tv/claim/ (expires in 4 minutes)

**Automation & Downloads:**
- `SONARR_TV_PATH`: TV shows storage location
- `SONARR_DOWNLOADS_PATH`: Completed downloads location (should match Transmission)
- `TRANSMISSION_DOWNLOADS_PATH`: Where Transmission saves downloads
- `TRANSMISSION_WATCH_PATH`: Directory for auto-adding .torrent files
- `TRANSMISSION_USER`: Transmission web UI username
- `TRANSMISSION_PASS`: Transmission web UI password

**VPN:**
- `TAILSCALE_AUTHKEY`: Auth key from https://login.tailscale.com/admin/settings/keys
- `TAILSCALE_EXTRA_ARGS`: Additional Tailscale arguments (e.g., `--advertise-exit-node`)

**Container permissions:**
- `LOCAL_USER`: PUID for file permissions
- `LOCAL_GROUP`: PGID for file permissions

### Configuration Files
Main configuration is in `config/configuration.yaml` which uses split configuration:
- `automations.yaml`: Home Assistant automations
- `scripts.yaml`: Reusable scripts
- `scenes.yaml`: Scene definitions
- `secrets.yaml`: Secrets using `!env_var` directive to pull from environment

**Integrated services:**
- `recorder`: Uses `!secret recorder_db_url` (references `HASS_DB_CONNECTION`)
- `mqtt`: Connects to LavinMQ (CloudAMQP) with credentials from secrets
  - Discovery enabled for automatic device configuration
  - Discovery prefix: `homeassistant`

### Storage Directory
`config/.storage/` is mostly gitignored except for `core.config`. This contains Home Assistant's internal state and should not be manually edited.

### Traefik Reverse Proxy
Traefik acts as the main entry point for all web services:
- **Automatic service discovery**: Services are auto-discovered via Docker labels
- **Domain-based routing**: Each service accessible via `servicename.DOMAIN`
- **Configuration**: `traefik/traefik.yml` contains main Traefik configuration
- **Dashboard**: Enabled on port 8080 for monitoring routes and services
- Services exposed through Traefik: AdGuard Home, Home Assistant, Jellyfin, Plex, Sonarr, Transmission
- Services NOT exposed: MariaDB (database), Tailscale (uses host network)

## Common Commands

### Start the stack
```bash
docker-compose up -d
```

### View logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f traefik
docker-compose logs -f adguard
docker-compose logs -f homeassistant
docker-compose logs -f mariadb
docker-compose logs -f jellyfin
docker-compose logs -f plex
docker-compose logs -f sonarr
docker-compose logs -f transmission
docker-compose logs -f tailscale
```

### Restart after config changes
```bash
# Restart Home Assistant container
docker-compose restart homeassistant

# Or use Home Assistant's configuration check and reload (requires CLI in container)
docker exec home-assistant ha core check
docker exec home-assistant ha core restart
```

### Stop the stack
```bash
docker-compose down
```

### Access MariaDB
```bash
docker exec -it mariadb mysql -u root -p
# Enter MYSQL_ROOT_PASSWORD when prompted
```

### Backup database
```bash
docker exec mariadb mysqldump -u root -p${MYSQL_ROOT_PASSWORD} ${HASS_DB_NAME} > backup.sql
```

## Development Notes

**Web UIs (via Traefik):**
- Traefik Dashboard: http://localhost:8080
- AdGuard Home: http://adguard.localhost (or http://localhost:3000 direct for initial setup)
- Home Assistant: http://hass.localhost (or http://localhost:8123 direct)
- Jellyfin: http://jellyfin.localhost (or http://localhost:8096 direct)
- Plex: http://plex.localhost (or http://localhost:32400/web direct)
- Sonarr: http://sonarr.localhost (or http://localhost:8989 direct)
- Transmission: http://transmission.localhost (or http://localhost:9091 direct)

**Note:** For `*.localhost` domains to work, your browser must support automatic resolution of .localhost subdomains (most modern browsers do). Alternatively, access services via direct ports.

**Configuration:**
- Home Assistant configuration validation happens on restart
- When modifying YAML files, be mindful of indentation (YAML is whitespace-sensitive)
- The `.env` file must be created locally before first run (use `sample.env` as template)
- Database connection string format: `mysql://user:password@host/database`
- MQTT connection can be verified in Home Assistant: Configuration → Integrations → MQTT

**Setup Steps:**
1. **Traefik**: Set `DOMAIN` in `.env` (use `localhost` for local development, or your domain for production)
2. **AdGuard Home**: 
   - First-time setup: Go to http://localhost:3000
   - Create admin username and password
   - Configure DNS settings (listen on all interfaces, port 53)
   - After setup, access via http://adguard.localhost or http://localhost:3000
   - **Configure devices**: Set device DNS to your server's IP (172.16.166.12 for containers, or host IP for external devices)
3. **Plex**: Get claim token from https://www.plex.tv/claim/ and add to `.env` before starting
3. **Tailscale**: 
   - Get auth key from https://login.tailscale.com/admin/settings/keys
   - Add to `.env` as `TAILSCALE_AUTHKEY`
   - Start the stack: `docker-compose up -d`
   - **Enable HTTPS**: Go to https://login.tailscale.com/admin/machines → Find "homeserver" → Click "Enable HTTPS"
   - Access services remotely at: `https://homeserver.TAILNET.ts.net:PORT` (e.g., `https://homeserver.tail123.ts.net:8123`)
4. **Sonarr + Transmission**: In Sonarr web UI, add Transmission as download client:
   - Settings → Download Clients → Add → Transmission
   - Host: `transmission.hass` or `172.16.166.104`
   - Port: `9091`
   - Username/Password: From `.env` (`TRANSMISSION_USER`/`TRANSMISSION_PASS`)
5. **Shared Downloads**: Ensure `SONARR_DOWNLOADS_PATH` and `TRANSMISSION_DOWNLOADS_PATH` point to the same directory

**Using AdGuard Home as Network DNS:**

Once AdGuard is configured, you can use it as your DNS server:

- **For host machine**: Set DNS to `172.16.166.12` (AdGuard's container IP)
- **For other containers**: Add to docker-compose.yml service:
  ```yaml
  dns:
    - 172.16.166.12
  ```
- **For network devices**: Set DNS to your host machine's IP address
- **For router-wide**: Configure your router's DHCP to use your server's IP as DNS

AdGuard will block ads and trackers network-wide and provide DNS analytics.

## Advanced: Traefik + Let's Encrypt with Tailscale (Option 2)

**Current Setup:** Tailscale HTTPS is enabled (Option 1). Services are accessible at `https://homeserver.TAILNET.ts.net:PORT`

**Future Enhancement:** For cleaner URLs like `https://hass.TAILNET.ts.net` (without port numbers), you can configure Traefik to handle Let's Encrypt certificates for your Tailscale domain.

### Why Option 2?
- **Cleaner URLs**: `https://hass.tailnet.ts.net` instead of `https://homeserver.tailnet.ts.net:8123`
- **Single entry point**: All services through port 443
- **Centralized SSL**: Traefik manages all certificates
- **Custom routing**: Full control over URL structure

### How to Implement Option 2

#### Step 1: Get Tailscale Certificate Domain
1. Your Tailscale machine gets a hostname like `homeserver.tail123abc.ts.net`
2. You can request certs for `*.tail123abc.ts.net` or specific subdomains

#### Step 2: Update Traefik Configuration
Edit `traefik/traefik.yml`:

```yaml
# Add Let's Encrypt configuration
certificatesResolvers:
  tailscale:
    acme:
      email: your-email@example.com
      storage: /etc/traefik/acme.json
      # Use DNS challenge for wildcard certs
      dnsChallenge:
        provider: tailscale  # or your DNS provider
        delayBeforeCheck: 0

# Update entryPoints to use SSL
entryPoints:
  web:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
  websecure:
    address: ":443"
    http:
      tls:
        certResolver: tailscale
```

#### Step 3: Update docker-compose.yml
1. Uncomment `TS_CERT_DOMAIN` in Tailscale service environment variables
2. Set `TAILSCALE_CERT_DOMAIN=*.yourtailnet.ts.net` in `.env`
3. Update service labels to use `websecure` entrypoint and enable TLS

Example for Home Assistant:
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.homeassistant.rule=Host(`hass.${TAILSCALE_DOMAIN}`)"
  - "traefik.http.routers.homeassistant.entrypoints=websecure"
  - "traefik.http.routers.homeassistant.tls=true"
  - "traefik.http.routers.homeassistant.tls.certresolver=tailscale"
  - "traefik.http.services.homeassistant.loadbalancer.server.port=8123"
```

#### Step 4: Add acme.json for Certificate Storage
```bash
touch traefik/acme.json
chmod 600 traefik/acme.json
```

#### Step 5: Update Environment Variables
Add to `.env`:
```bash
TAILSCALE_DOMAIN=tail123abc.ts.net
TAILSCALE_CERT_DOMAIN=*.tail123abc.ts.net
```

#### Step 6: Restart Services
```bash
docker-compose down
docker-compose up -d
```

### Access Pattern Comparison

**Option 1 (Current):**
- `https://homeserver.tailnet.ts.net:8123` - Home Assistant
- `https://homeserver.tailnet.ts.net:8096` - Jellyfin
- `https://homeserver.tailnet.ts.net:8989` - Sonarr

**Option 2 (After configuration):**
- `https://hass.tailnet.ts.net` - Home Assistant
- `https://jellyfin.tailnet.ts.net` - Jellyfin
- `https://sonarr.tailnet.ts.net` - Sonarr

### Notes
- Option 1 is simpler and works immediately after enabling HTTPS in Tailscale
- Option 2 requires more configuration but provides cleaner URLs
- Both options provide valid Let's Encrypt SSL certificates
- You can migrate from Option 1 to Option 2 at any time without data loss
