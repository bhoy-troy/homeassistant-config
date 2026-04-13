# Traefik Configuration

## Current Setup: Basic HTTP Routing

Traefik is currently configured for HTTP routing on the local network and via Tailscale.

**Access services:**
- Local: `http://service.localhost` (e.g., `http://hass.localhost`)
- Tailscale (after enabling HTTPS): `https://homeserver.TAILNET.ts.net:PORT`

## Future Enhancement: Let's Encrypt + Tailscale

See **CLAUDE.md** section "Advanced: Traefik + Let's Encrypt with Tailscale (Option 2)" for complete instructions on:

- Setting up Let's Encrypt certificates for Tailscale domains
- Configuring custom subdomains (e.g., `https://hass.tailnet.ts.net`)
- Migrating from port-based access to subdomain-based access

**TL;DR Benefits:**
- Cleaner URLs: `https://hass.tailnet.ts.net` instead of `https://homeserver.tailnet.ts.net:8123`
- Automatic SSL certificate management
- Single HTTPS entry point (port 443) for all services

## Files in this Directory

- `traefik.yml` - Main Traefik configuration
- `acme.json` - Let's Encrypt certificates (created when Option 2 is enabled, gitignored)
- `README.md` - This file
