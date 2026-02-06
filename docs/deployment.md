# Deployment

## Environments

| Environment | Description | Status |
|-------------|-------------|--------|
| Production | Proxmox VE on Intel N100 (192.168.1.10) | Active |

This is a single-environment infrastructure project. All services run on one physical host.

## Requirements

- Intel N100 mini PC (or compatible x86_64 hardware)
- 11+ GB RAM, 1+ TB storage (SSD recommended)
- Proxmox VE 8.x installed
- Internet connection (for Cloudflare Tunnel and package updates)
- Cloudflare account with a domain (for tunnel routing)
- Tailscale account (for VPN access)

## Container provisioning

### General LXC creation pattern

```bash
# Create an unprivileged LXC container
pct create <ID> local:vztmpl/ubuntu-24.04-standard_24.04-2_amd64.tar.zst \
  --hostname <name> \
  --memory <MB> \
  --cores <N> \
  --rootfs local-lvm:<GB> \
  --net0 name=eth0,bridge=vmbr0,ip=<IP>/24,gw=192.168.1.1 \
  --unprivileged 1

# Start and enter
pct start <ID>
pct enter <ID>
```

### Service-specific setup

**CT100 (Proxy):** Install cloudflared + Tailscale. Configure tunnel routes to internal services.

**CT101 (Pi-hole):** Install Pi-hole with static IP 192.168.1.80. Configure as network DNS server on the router.

**CT102 (AirPlay):** Privileged container with `/dev/snd` bind mount. Install Shairport-Sync with USB DAC configuration.

**CT103 (Jellyfin):** Mount datapool media volume. Install Jellyfin + Transmission + Samba. Configure SMB shares restricted to LAN + Tailscale.

**CT104 (Preview):** Install Node.js + nginx. Deploy Next.js staging site with systemd service.

**CT105 (n8n):** Install Docker. Deploy n8n + PostgreSQL via Docker Compose.

**QM200 (Home Assistant):** Create QEMU VM with UEFI boot. Attach USB devices (Zigbee stick, Bluetooth adapter). Install HAOS image.

## Startup order

Configure in Proxmox Web UI under each container/VM options:

| Order | ID | Service | Reason |
|-------|----|---------|--------|
| 1 | CT100 | Proxy | Tunnel must be up before other services are accessible |
| 2 | CT103 | Jellyfin | Media server (if enabled) |
| 3 | CT101 | Pi-hole | DNS service for the network |
| 4 | QM200 | Home Assistant | Home automation |
| 5 | CT102/CT105 | AirPlay/n8n | On-demand services |

## Backup strategy

### Automated backups (vzdump)

```bash
# Via Proxmox Web UI:
# Datacenter → Backup → Add
# Schedule: Daily 02:00
# Selection: All
# Storage: local
# Retention: 7 days
# Compression: ZSTD
# Mode: Snapshot
```

### ZFS snapshots

```bash
# Manual snapshot before changes
zfs snapshot rpool/data@pre-update-$(date +%Y%m%d)
zfs snapshot datapool/media@pre-update-$(date +%Y%m%d)

# Monthly scrub (automated via cron)
zpool scrub rpool
zpool scrub datapool
```

### macOS/iOS Shortcuts backup

One-click backup automation:
1. Taps "Backup Proxmox" shortcut on Mac or iPhone
2. Script connects via Tailscale SSH
3. Creates ZFS snapshots + full vzdump backups
4. Downloads backup files to `~/ProxmoxBackups/YYYY-MM-DD/`
5. Auto-cleans backups older than 7 days
6. Sends macOS notification on completion

### Recovery procedures

**Container rollback:**
```bash
pct rollback <ID> <snapshot-name>
pct start <ID>
```

**Full container restore:**
```bash
pct restore <ID> /var/lib/vz/dump/vzdump-lxc-<ID>-<date>.tar.zst
```

**ZFS pool recovery:**
```bash
zfs rollback rpool/data@<snapshot>
```

## Rollback

For any configuration change:
1. Create a snapshot before the change: `pct snapshot <ID> pre-change`
2. Apply the change
3. Verify services are working
4. If broken: `pct rollback <ID> pre-change`

For full disaster recovery:
1. Reinstall Proxmox VE on the host
2. Restore container backups from Mac (via Tailscale or USB)
3. Reconfigure Cloudflare Tunnel and Tailscale
4. Verify all services and DNS routing

## Health checks

```bash
# Container/VM status
pct list && qm list

# ZFS pool health
zpool status

# Service-specific
curl -s http://192.168.1.80/admin/ | head -1  # Pi-hole
curl -s http://192.168.1.186:8096/health       # Jellyfin
# Home Assistant: check web UI at :8123

# Resource usage
htop
df -h
zpool list
```
