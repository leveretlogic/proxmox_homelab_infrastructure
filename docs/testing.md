# Testing

No automated test suite. Infrastructure is validated through manual verification of service availability, network connectivity, and backup integrity.

## Verification

```bash
# Container status
pct list

# Service health checks
curl -s http://192.168.1.103/health    # Registo Horas backend
ping 192.168.1.100                      # Proxmox host

# Tailscale connectivity
tailscale status

# ZFS pool health
zpool status

# Backup verification
ls -la /var/lib/vz/dump/
```

## Notes

- Each container validated after provisioning by checking service endpoints
- Firewall rules tested by attempting connections from outside allowed ranges
- Backup restore tested by creating a snapshot and rolling back a test container
- DNS resolution verified through Pi-hole query logs
