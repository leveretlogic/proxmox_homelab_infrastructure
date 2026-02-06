# Security

## Threat model

### What we protect
- Personal data and media files stored on the server
- Home network from external attacks
- Service availability and integrity
- API tokens and credentials (Cloudflare, Tailscale, Notion, n8n)

### From whom
- External attackers scanning for exposed services
- Automated bots attempting SSH brute force
- DNS-based tracking and advertising (blocked by Pi-hole)
- Lateral movement from a compromised container to the host or other containers

### Assumptions
- The Proxmox host is physically secured
- The home router provides basic NAT (no ports forwarded)
- Cloudflare and Tailscale infrastructure is trusted
- Containers running untrusted workloads are isolated via LXC namespaces

## Security audit results

A systematic security audit was performed (October 2025), identifying 20 vulnerabilities and reducing the overall risk score from **7.5/10 to 3.0/10**.

Key remediations:
- Disabled root SSH login, enforced key-only authentication
- Installed and configured UFW firewall on the host
- Deployed fail2ban for SSH brute-force protection
- Restricted SMB shares to LAN + Tailscale interfaces only
- Moved to unprivileged containers where possible

## Controls

### Network security

**UFW firewall (host):**
```
Default: deny incoming, allow outgoing
Allow: Tailscale interface (all traffic)
Allow: vmbr0 from 192.168.1.0/24 (LAN only)
Deny: all other incoming from 0.0.0.0/0
```

**Cloudflare Tunnel:** All public traffic passes through Cloudflare's network. No ports are open on the router. DDoS protection is provided by Cloudflare's CDN.

**Tailscale VPN:** Zero-trust mesh network. Each device must authenticate individually. All traffic is end-to-end encrypted. NAT traversal is automatic.

### SSH hardening

| Setting | Value |
|---------|-------|
| PermitRootLogin | no |
| PubkeyAuthentication | yes |
| PasswordAuthentication | no |
| AllowUsers | admin |
| MaxAuthTries | 3 |
| ClientAliveInterval | 300s |

SSH access is restricted to the Tailscale interface only. No SSH from the public internet.

### Fail2ban

- Monitors sshd for brute-force attempts
- Ban time: 1 hour
- Max retries: 3 attempts in 10 minutes
- Prevents automated credential stuffing

### Container isolation

- **Unprivileged containers** (CT100, CT101, CT104, CT105): UID mapping prevents container root from being host root
- **Privileged container** (CT102): Required for audio device passthrough, AppArmor profile applied
- **QEMU VM** (QM200): Full hardware-level isolation for Home Assistant

### SMB/CIFS restrictions

Samba file shares (CT103) are bound to:
- LAN interface (192.168.1.0/24)
- Tailscale interface

No SMB traffic is routable from the public internet.

## Secrets and access

| Secret | Location | Protection |
|--------|----------|------------|
| SSH keys | `~/.ssh/authorized_keys` on host | Key-based auth only, no password |
| Cloudflare Tunnel token | CT100 `/etc/cloudflared/` | File permissions, not in git |
| Tailscale auth key | CT100 Tailscale daemon | Device-bound authentication |
| n8n credentials | CT105 `/opt/n8n/.env` | File permissions (0600) |
| Proxmox Web UI | https://192.168.1.10:8006 | Password auth, LAN + Tailscale only |

## Limitations

### No automated offsite backup
Backups are currently stored locally on the Proxmox host and downloaded to a Mac via Tailscale. There is no cloud or offsite backup. A disk failure on the host could result in data loss.

### DHCP on critical containers
CT100 (proxy) and QM200 (Home Assistant) still use DHCP. If the router assigns a different IP, Cloudflare Tunnel routing breaks. Static IPs should be configured.

### No VLAN segmentation
All containers and the host share the same network segment (192.168.1.0/24). IoT devices (Home Assistant) are not isolated from other traffic. VLAN segmentation is planned.

### Monitoring not operational
Grafana and Prometheus are installed but not configured with dashboards. No automated alerting for service failures or resource exhaustion.

### Client-side authentication gaps
Some services (Jellyfin, Pi-hole web UI) rely on their own authentication. There is no centralized authentication or SSO across services.
