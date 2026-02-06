# Architecture

## Overview

A single Intel N100 mini PC runs Proxmox VE 8.4 hosting 5 LXC containers and 1 QEMU VM. Services are exposed through three network planes: public internet via Cloudflare Tunnel (CT100), private access via Tailscale mesh VPN, and the local LAN (192.168.1.0/24). Two ZFS pools provide data integrity — a system pool (236 GB) for containers and a media pool (928 GB) for Jellyfin content.

## Network topology

```
                    ┌──────────────────────────────────┐
                    │         PUBLIC INTERNET           │
                    └──────────────┬───────────────────┘
                                   │
                    ┌──────────────▼───────────────────┐
                    │      Cloudflare Network           │
                    │      (DDoS protection, CDN)       │
                    └──────────────┬───────────────────┘
                                   │ Tunnel
                    ┌──────────────▼───────────────────┐
                    │  CT100 - Proxy                     │
                    │  (cloudflared + Tailscale)         │
                    │  Routes:                           │
                    │  ├─ home.pixelcompile.com → QM200  │
                    │  ├─ media.pixelcompile.com → CT103 │
                    │  ├─ n8n.pixelcompile.com → CT105   │
                    │  └─ preview.pixelcompile.com→CT104 │
                    └──────────────┬───────────────────┘
                                   │
    ┌──────────────────────────────┼──────────────────────────────┐
    │                    Proxmox VE Host                           │
    │                    Intel N100 / 11GB RAM                     │
    │                    vmbr0 (192.168.1.10)                      │
    │                                                              │
    │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
    │  │ CT101    │ │ CT102    │ │ CT103    │ │ CT104        │   │
    │  │ Pi-hole  │ │ AirPlay  │ │ Jellyfin │ │ Preview Site │   │
    │  │ DNS :53  │ │ Speaker  │ │ :8096    │ │ Next.js :3000│   │
    │  │ .1.80    │ │ (DHCP)   │ │ .1.186   │ │ .1.212       │   │
    │  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │
    │                                                              │
    │  ┌──────────┐ ┌─────────────────────────────────────────┐   │
    │  │ CT105    │ │ QM200 - Home Assistant OS (QEMU VM)     │   │
    │  │ n8n      │ │ :8123 / USB: Zigbee, Bluetooth          │   │
    │  │ :5678    │ │ 2 vCPU / 2GB RAM / 32GB disk            │   │
    │  └──────────┘ └─────────────────────────────────────────┘   │
    │                                                              │
    │  Storage:                                                    │
    │  ├─ rpool (ZFS): 236GB — system + containers                │
    │  └─ datapool (ZFS): 928GB — media (Jellyfin library)        │
    └──────────────────────────────────────────────────────────────┘
                                   │
                    ┌──────────────▼───────────────────┐
                    │      Tailscale Mesh VPN            │
                    │  (encrypted, all devices)          │
                    └──────────────────────────────────┘
```

## Container and VM inventory

| ID | Name | Type | Status | CPU | RAM | Disk | Role |
|-----|------|------|--------|-----|-----|------|------|
| CT100 | proxy | LXC | Running | 1 | 512 MB | 4 GB | Cloudflare Tunnel + Tailscale gateway |
| CT101 | pi-hole | LXC | Running | 2 | 512 MB | 4 GB | DNS + network-wide ad blocking |
| CT102 | airplay | LXC | Stopped | 1 | 256 MB | 4 GB | AirPlay mirroring (Shairport-Sync) |
| CT103 | jellyfin | LXC | Stopped | 2 | 4 GB | 18 GB | Media server + torrent + SMB |
| CT104 | preview-campaign | LXC | Stopped | 2 | 2 GB | 10 GB | Next.js staging deployment |
| CT105 | n8n | LXC | Stopped | 2 | 4 GB | 30 GB | Workflow automation + PostgreSQL |
| QM200 | haos | VM | Running | 2 | 2 GB | 32 GB | Home Assistant OS |

**Startup order:** CT100 (proxy) → CT103 (jellyfin) → CT101 (pi-hole) → QM200 (home assistant) → CT102/CT105 (on-demand)

## Storage architecture

### ZFS pools

| Pool | Size | Used | Purpose |
|------|------|------|---------|
| rpool | 236 GB | ~60 GB | System, container rootfs, configs |
| datapool | 928 GB | 625 GB | Media library (Jellyfin), downloads |

**ZFS features used:**
- Checksums for silent data corruption detection
- Snapshots for instant rollback before changes
- ZSTD compression for media storage
- Monthly scrub schedule for pool integrity verification

## Network planes

### Public access (Cloudflare Tunnel)
Internet traffic flows through Cloudflare's network to a tunnel endpoint in CT100, then routes to internal services. No home IP is exposed, no ports are forwarded on the router.

### Private access (Tailscale VPN)
Encrypted mesh network connecting all personal devices (Mac, iPhone) to Proxmox services. Used for SSH administration, backup downloads, and accessing services not publicly exposed.

### Local LAN (192.168.1.0/24)
Direct factory/home network access. Pi-hole (CT101) serves as the DNS server for the entire LAN, blocking ads and tracking domains at the network level.
