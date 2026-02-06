# Proxmox Homelab Infrastructure

Production self-hosted platform on Proxmox VE running 6 services across LXC containers and a QEMU VM, with Cloudflare Tunnel for public access, Tailscale VPN for private networking, and ZFS storage with automated backups.

**Status:** Active
**Live:** Not public (self-hosted) · **Docs:** [/docs](/docs) · **Demo:** [/docs/assets/demo.gif](/docs/assets/demo.gif)

## Demo

![Demo](/docs/assets/demo.gif)

## Why this exists

- Needed a centralized, self-hosted platform for media streaming, home automation, DNS ad-blocking, workflow automation, and staging deployments — without paying for cloud services
- Required secure public access to select services without exposing a home IP or opening router ports
- Wanted to consolidate multiple ad-hoc solutions into a properly managed, documented, and backed-up infrastructure

## Key features

- 5 LXC containers + 1 QEMU VM on an Intel N100 mini PC (11 GB RAM, 1.1 TB ZFS storage)
- Cloudflare Tunnel for zero-trust public access — no port forwarding, no exposed IP
- Tailscale mesh VPN for encrypted private access from any device
- Pi-hole DNS with network-wide ad blocking
- One-click backup automation via macOS/iOS Shortcuts over Tailscale
- Security-hardened: risk score reduced from 7.5 to 3.0/10 through systematic audit

## Tech stack

- Virtualization: Proxmox VE 8.4 (Debian 12 Bookworm)
- Containers: LXC (5 unprivileged/privileged containers)
- VMs: QEMU/KVM (Home Assistant OS)
- Networking: Cloudflare Tunnel, Tailscale, UFW, Pi-hole
- Storage: ZFS (two pools — system + media)
- Automation: Bash scripts, macOS Shortcuts, n8n
- Services: Jellyfin, Home Assistant, Pi-hole, Shairport-Sync, Next.js staging

## Architecture (quick view)

- Intel N100 host runs Proxmox VE with 5 LXC containers (proxy, DNS, media, staging, automation) and 1 VM (Home Assistant)
- Three network planes: public internet via Cloudflare Tunnel, private VPN via Tailscale, and local LAN (192.168.1.0/24)
- ZFS provides data integrity with checksums, snapshots for instant rollback, and compression for the 928 GB media pool

See: [/docs/architecture.md](/docs/architecture.md)

## Getting started

```bash
# This is an infrastructure project — no "npm install" here.
# See /docs/deployment.md for full provisioning steps.

# Quick health check (requires Tailscale access)
ssh admin@<tailscale-ip>
pct list                    # List containers
qm list                    # List VMs
zpool status               # Check ZFS pool health
```

## Quality

- **Tests:** Manual verification via health checks and service dashboards
- **CI:** None (infrastructure-as-documentation, not infrastructure-as-code)
- **Known limits:**
  - Intel N100 with 11 GB RAM limits concurrent running services (3:1 CPU overcommit)
  - No automated offsite backup (backups download to Mac via Tailscale)
  - Some containers still use DHCP instead of static IPs
  - Monitoring stack (Grafana/Prometheus) installed but not fully configured

## Screenshots

| Description | Screenshot |
|-------------|------------|
| Proxmox node overview | ![Screenshot](/docs/assets/screenshot-01.png) |
| Network topology diagram | ![Screenshot](/docs/assets/screenshot-02.png) |
| Pi-hole dashboard | ![Screenshot](/docs/assets/screenshot-03.png) |

## License

MIT - see [LICENSE](LICENSE)
