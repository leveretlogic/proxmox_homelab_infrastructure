# Decisions

## Decision log

### LXC containers over VMs for most services

**Decision:** Use LXC unprivileged containers for all services except Home Assistant, which requires a full QEMU VM.

**Why:** LXC containers use ~1/10th the resources of a VM with near-native performance. On an Intel N100 with 11 GB RAM, every megabyte counts. LXC also starts instantly, simplifies snapshot management, and shares the host kernel.

**Tradeoffs:**
- Less isolation than full VMs (acceptable for personal services)
- Some services need privileged mode for hardware access (CT102 for USB audio passthrough)
- Home Assistant OS requires its own kernel for device integrations, so it must run as a VM

### Cloudflare Tunnel over port forwarding

**Decision:** Route all public traffic through Cloudflare Tunnel instead of opening router ports or using dynamic DNS.

**Why:**
- Home IP is never exposed to the internet
- Built-in DDoS protection via Cloudflare's CDN
- Works behind restrictive ISPs that block incoming connections
- No need to manage dynamic DNS or router NAT rules
- Free tier covers all current needs

**Tradeoffs:**
- Dependency on Cloudflare's infrastructure and policies
- Slightly higher latency (traffic routes through Cloudflare before reaching home)
- Tunnel daemon (cloudflared) must be running in CT100 at all times

### Tailscale for zero-trust private access

**Decision:** Use Tailscale mesh VPN for all administrative and private access instead of OpenVPN or WireGuard configured manually.

**Why:**
- Zero-trust model: each device authenticates individually
- NAT traversal is automatic (works from mobile networks, coffee shops, anywhere)
- End-to-end encryption without managing certificates
- MagicDNS for easy service discovery
- Free for personal use

**Tradeoffs:**
- Dependency on Tailscale's coordination servers (data is still peer-to-peer)
- Cannot easily share access with non-Tailscale users
- Tailscale client must be installed on every device

### ZFS over ext4 for storage

**Decision:** Use ZFS for both the system pool and media pool instead of ext4 or Btrfs.

**Why:**
- Data integrity through checksums — detects silent corruption before it causes data loss
- Instant snapshots for rollback before risky changes
- Built-in compression (ZSTD) saves space on the media pool
- Native Proxmox integration for snapshot/backup operations
- Path to RAID expansion when adding drives in the future

**Tradeoffs:**
- Higher RAM usage (ZFS ARC cache)
- More complex than ext4 (pool management, scrub scheduling)
- Cannot easily shrink pools after creation

### Two separate ZFS pools

**Decision:** Maintain `rpool` (system) and `datapool` (media) as separate ZFS pools on separate drives.

**Why:** Isolates system I/O from media streaming I/O. A large media transfer won't impact container performance. Also allows different backup strategies (system pool: frequent snapshots, media pool: less frequent).

### Unprivileged containers by default

**Decision:** All containers run unprivileged unless hardware access forces privileged mode.

**Why:** Unprivileged containers map UIDs to an unprivileged range on the host. Even if an attacker escapes the container, they have no root access on the host.

**Exception:** CT102 (AirPlay) runs privileged because Shairport-Sync needs direct access to `/dev/snd` for USB audio DAC passthrough.

## Alternatives considered

### Docker Compose for all services
Rejected because Proxmox provides better resource isolation, snapshot management, and a web UI for administration. Docker adds an unnecessary abstraction layer when LXC is natively supported.

### OpenVPN for remote access
Rejected in favor of Tailscale. OpenVPN requires certificate management, port forwarding, and manual configuration on each device. Tailscale handles all of this automatically.

### Nginx Proxy Manager for reverse proxy
Rejected because Cloudflare Tunnel handles routing natively. NPM would add complexity without benefit when traffic already flows through Cloudflare's network.

### Cloud hosting (VPS) for services
Rejected because the primary goal was learning infrastructure management and eliminating recurring cloud costs. A one-time hardware investment (Intel N100 mini PC) replaced monthly VPS fees.

## Open questions

- VLAN segmentation for IoT devices (Home Assistant) vs. general traffic
- Automated offsite backup to cloud storage (currently manual to Mac)
- Grafana/Prometheus dashboard configuration (installed but not yet configured)
- Static IP assignment for CT100 and QM200 (currently DHCP)
