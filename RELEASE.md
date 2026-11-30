# nzbgetvpn Release Notes

## v26.3.3 (2026-11-30)
**New: optional auto-resume after a config-error pause**

- Set `AUTO_RESUME_ON_CONFIG_ERROR=true` and the monitor resumes NZBGet when its latest start paused everything for config errors and every directory in its Paths section reads again. Off by default.
- It acts once per NZBGet start, so pausing NZBGet by hand afterwards still works.
- New series `nzbgetvpn_nzbget_auto_resumes_total` when it is on.
- No changes to the VPN or kill switch. NZBGet is still 26.3.

See CHANGELOG.md for the full list.

---

## v26.3.2 (2026-11-16)
**New: metrics that show when NZBGet is paused**

- `/metrics` now reports NZBGet's own state: `nzbgetvpn_nzbget_download_paused`, `_post_paused`, `_scan_paused`, `_download_rate_bytes`, `_remaining_bytes`, `_server_standby` and `_config_error`.
- NZBGet pauses everything when it starts with a config error, such as a download directory it cannot read, and stays paused after the cause clears. The health check cannot see that. Alert on `nzbgetvpn_nzbget_download_paused == 1 and nzbgetvpn_nzbget_remaining_bytes > 0`.
- The series are left out when NZBGet's API does not answer, so add an `absent()` alert next to it.
- No changes to the VPN or kill switch. NZBGet is still 26.3.

See CHANGELOG.md for the full list.

---

## v26.3.1 (2026-10-28)
**Update: base image security fixes**

- Base image is now LinuxServer NZBGet v26.3-ls269 (was v26.3-ls267). NZBGet is still 26.3.
- Picks up libexpat 2.9.0, which fixes CVE-2026-102633 and CVE-2026-77214, along with c-ares, musl, ca-certificates and tzdata updates.
- No changes to the VPN, kill switch or monitoring.

See CHANGELOG.md for the full list.

---

## v26.3.0 (2026-10-14)
**Update: NZBGet 26.3**

- Base image is now LinuxServer NZBGet v26.3-ls267 (was v26.2-ls249).
- Upstream 26.3 hardens web auth token generation and unpack-dir symlink handling, fixes segfaults, data races and a SkipWrite spin loop, adds per-feed certificate verification, and updates 7-Zip to 26.02 and UnRAR to 7.23.
- No changes to the VPN, kill switch or monitoring.

See CHANGELOG.md for the full list.

---

## v26.2.7 (2026-10-08)
**Fix: the firewall is locked from the moment the container starts**

- A new entrypoint blocks everything but loopback before s6-overlay's `/init` runs. Until now the container had open network access for the few seconds before `vpn-setup.sh` built the kill switch.
- `VPN_PROVIDER` config downloads still work. The provider script opens DNS and HTTP(S) for itself and closes them again when it finishes.
- `DOCKER_MODS` can no longer be installed, since they download before the tunnel exists.

See CHANGELOG.md for the full list.

---

## v26.2.6 (2026-09-25)
**Fix: a failed VPN setup leaves only loopback open**

- If `vpn-setup.sh` fails, the firewall is locked down to loopback only instead of keeping the rules used while the kill switch is built. On Docker networks this also closes 127.0.0.11.
- The Dockerfile no longer takes VPN credentials as build arguments, so they can never be stored in the image. Set them at runtime as before.

See CHANGELOG.md for the full list.

---

## v26.2.5 (2026-09-25)
**Fix: hostname VPN servers resolve on Docker networks, without a DNS leak**

- `vpn-setup.sh` no longer flushes the nat table, which removed the rules behind Docker's embedded DNS server (127.0.0.11) on Compose networks. Hostname remotes, including every `VPN_PROVIDER=pia` config, can be resolved again. Kubernetes was not affected.
- 127.0.0.11 is only used to resolve the VPN servers and is blocked once the kill switch is built, because Docker 28 and later forward its queries from the host, outside the tunnel.
- WireGuard without `DNS =` or `NAME_SERVERS` falls back to 1.1.1.1 and 8.8.8.8 through the tunnel.
- The Dockerfile uses plain ENV defaults (same values), and CI fails on Dockerfile lint warnings.

See CHANGELOG.md for the full list.

---

## v26.2.4 (2026-09-24)
**Fix: the kill switch stays closed while it is rebuilt, and services start after it**

- Watchdog VPN restarts can succeed. `ip route add` for `LAN_NETWORK` failed on a rerun and stopped `vpn-setup.sh` before the tunnel was allowed. It now uses `ip route replace`.
- The firewall policies stay DROP throughout setup and every watchdog rerun. Only loopback, the VPN servers and, for hostname servers, DNS to the configured nameservers are allowed until the kill switch is built.
- Hostname remotes and WireGuard endpoints get kill switch exceptions. OpenVPN hostnames are pinned to the addresses they resolved to.
- NZBGet, Privoxy, monitoring, the watchdog and OpenVPN wait for cont-init, so nothing runs before the kill switch exists.
- Established traffic may leave `eth0` only as replies, so a tunnel connection cannot continue over the default route after the tunnel drops.

See CHANGELOG.md for the full list.

---

## v26.2.3 (2026-09-24)
**Fix: fallback VPN servers can connect, no false failures at startup, and one health probe instead of two**

- The kill switch now allows every `remote` in the OpenVPN config. Before, only the first one was allowed, so the fallback servers could never connect.
- The auto-restart watchdog waits for VPN setup plus a 120 second grace period (`AUTO_RESTART_STARTUP_GRACE`) before counting failures.
- The Docker `HEALTHCHECK` reports the monitoring server's cached result and only runs the full check when that result is stale.
- Removed the VPN monitor and kill switch helper scripts that were never installed in the image, along with their docs.
- Fast tests now run in CI on pull requests and before each release.

See CHANGELOG.md for the full list.

---

## v26.2.2 (2026-09-24)
**Fix: the restart watchdog now works, and VPN health is exported to Prometheus**

- The auto-restart service never received its environment under s6, and nothing ran the health check under Kubernetes, so the watchdog never acted. Both are fixed.
- Once `MAX_RESTART_ATTEMPTS` is used up the container exits with code 1 (`EXIT_ON_MAX_RESTARTS=true`) instead of the watchdog giving up.
- New gauges: `nzbgetvpn_healthy`, `nzbgetvpn_vpn_connected`, `nzbgetvpn_vpn_interface_up`. `nzbgetvpn_vpn_connected` is an end-to-end probe through the tunnel, not an interface check.
- `nzbgetvpn_response_time_seconds{check}` and `nzbgetvpn_success_rate_percent{check}` are emitted by default.
- `/metrics` is now Prometheus text on port 8080; `/prometheus` still works.

See CHANGELOG.md for the full list.

---

## v25.0.29 (2025-01-19) ✅ HEALTH MONITORING FIXED
**Critical Fix: Health Checks Now Show Meaningful Values**

### 🐛 Critical Bug Fixes
- **Fixed "unknown" status issue** - All health checks now report proper values (success/up/failed)
- **BusyBox compatibility** - Replaced `grep -oP` with `sed` commands for all architectures  
- **News server monitoring** - Reads directly from NZBGet config instead of environment variables
- **Status file creation** - Fixed jq commands to properly parse metrics JSON

### 📊 Health Monitoring Now Works
```json
{
  "status": "healthy", 
  "checks": {
    "nzbget": "success",
    "vpn_interface": "up",
    "dns": "success", 
    "news_server": "success"
  }
}
```

### ✅ What Was Fixed
1. **BusyBox Issue**: Line 163 `grep -oP` → `sed -n` for IP extraction
2. **Status Creation**: Fixed jq commands in lines 303-306 to read from metrics array
3. **News Server**: Modified to read from `/config/nzbget.conf` automatically
4. **Cross-Platform**: Now works on x86_64, ARM64, Raspberry Pi, all Linux distros

### 🧹 Repository Cleanup
- Removed `Dockerfile.fixed` (no longer needed)
- Removed `build-fixed.sh` (fixes now in main code)  
- Updated documentation to reflect working status
- Enhanced troubleshooting guide

### 🎯 Benefits for Users
- **Immediate functionality** - Health monitoring works out of the box
- **No configuration needed** - Automatically detects news servers from NZBGet
- **Better monitoring** - Accurate status for dashboards and alerting
- **Multi-arch support** - Same functionality on all platforms

---

## v25.0.28 (2024-12-19)
**Fix: Monitoring Port Access**

### 🔧 Critical Fix
- **Added missing monitoring INPUT rule**: VPN setup script now includes `iptables -A INPUT -i eth0 -p tcp --dport 8080 -j ACCEPT`
- **External monitoring access**: Monitoring endpoint now accessible from outside container without manual intervention
- **Out-of-the-box functionality**: No more need for manual firewall rule additions after deployment

### 🛡️ Security & Reliability  
- **Maintains VPN security**: Only adds necessary rule for monitoring port 8080
- **Consistent with other ports**: Follows same pattern as NZBGet UI (6789) and Privoxy (8118) rules
- **Automatic application**: Rule applied during VPN setup, no user intervention required

### 🐛 Bug Fixes
- **Resolves monitoring access issues**: External health checks and dashboards now work immediately
- **Eliminates manual fixes**: No more need to manually add iptables INPUT rules
- **Consistent container behavior**: All exposed ports now properly accessible

### 📋 Technical Details
The monitoring port (8080) was missing an INPUT iptables rule, causing external access to be blocked even though the port was exposed. The VPN setup script already included INPUT rules for:
- Port 6789 (NZBGet UI) ✅
- Port 8118 (Privoxy) ✅
- Port 8080 (Monitoring) ❌ **[NOW FIXED]**

This release adds the missing rule to ensure consistency and immediate functionality.

---

## v25.0.28 (2024-12-19)
**Fix: Monitoring Port Access**

### 🔧 Critical Fix
- **Added missing monitoring INPUT rule**: VPN setup script now includes `iptables -A INPUT -i eth0 -p tcp --dport 8080 -j ACCEPT`
- **External monitoring access**: Monitoring endpoint now accessible from outside container without manual intervention
- **Out-of-the-box functionality**: No more need for manual firewall rule additions after deployment

### 🛡️ Security & Reliability  
- **Maintains VPN security**: Only adds necessary rule for monitoring port 8080
- **Consistent with other ports**: Follows same pattern as NZBGet UI (6789) and Privoxy (8118) rules
- **Automatic application**: Rule applied during VPN setup, no user intervention required

### 🐛 Bug Fixes
- **Resolves monitoring access issues**: External health checks and dashboards now work immediately
- **Eliminates manual fixes**: No more need to manually add iptables INPUT rules
- **Consistent container behavior**: All exposed ports now properly accessible

### 📋 Technical Details
The monitoring port (8080) was missing an INPUT iptables rule, causing external access to be blocked even though the port was exposed. The VPN setup script already included INPUT rules for:
- Port 6789 (NZBGet UI) ✅
- Port 8118 (Privoxy) ✅
- Port 8080 (Monitoring) ❌ **[NOW FIXED]**

This release adds the missing rule to ensure consistency and immediate functionality.

---

## v25.0.27 (2025-06-13)
**Fix: VPN Kill Switch Chicken-and-Egg Problem**

### 🔧 Critical Fix
- **Fixed VPN connection failure**: Resolved the chicken-and-egg problem where the VPN kill switch blocked the UDP traffic needed to establish the VPN connection
- **Smart kill switch logic**: Now extracts VPN server details from OpenVPN config and allows connectivity to VPN server before applying traffic blocking rules
- **Auto-detection**: Automatically detects and allows traffic to the specific VPN server IP and port from the config file
- **Multi-protocol support**: Handles both UDP and TCP VPN connections
- **WireGuard support**: Includes exception for standard WireGuard port (51820/udp)

### 🛡️ Security & Reliability
- **Maintains security**: Kill switch still blocks all non-VPN traffic, preventing IP leaks
- **Graceful fallbacks**: If server detection fails, adds exceptions for common VPN ports (1194)
- **DNS resolution**: Resolves VPN hostnames to IP addresses for precise firewall rules

### 🐛 Bug Fixes
- **Resolves monitoring "unhealthy" status**: VPN can now connect properly, allowing health monitoring to show correct status
- **Eliminates container startup failures**: No more VPN connection timeouts during container startup
- **Fixes transmission UDP blocking**: Resolves similar issues affecting other VPN-enabled containers

### 📋 Technical Details
The root cause was that the VPN kill switch (`iptables -A OUTPUT -o eth0 -j DROP`) was blocking ALL outbound traffic on eth0, including the UDP packets needed for OpenVPN to connect to the VPN server. This created a circular dependency:
1. Kill switch blocks UDP → VPN can't connect
2. VPN can't connect → tun0 interface never created  
3. No tun0 → traffic remains blocked by kill switch

The fix adds a specific exception rule (`iptables -A OUTPUT -d $VPN_SERVER_IP -p udp --dport $VPN_SERVER_PORT -j ACCEPT`) before the DROP rule.

### 🔄 Upgrade Path
- **Automatic**: Existing containers will get the fix on restart
- **No configuration changes required**
- **Maintains compatibility**: All existing VPN configs continue to work

---

## v25.0.26 (2025-06-13)

# Release Instructions - Fixed Version with Monitoring

This document outlines the process for creating and releasing the fixed version of nzbgetvpn with BusyBox compatibility and enhanced monitoring.

## What's Fixed in This Release

### ✅ BusyBox Compatibility
- **Fixed health check script** - Replaced `grep -oP` with BusyBox-compatible sed commands
- **IP address extraction** - Now works reliably across all Linux distributions
- **Monitoring status** - Individual service checks now report correctly

### ✅ Enhanced Monitoring
- **Prometheus metrics** - Full integration with /prometheus endpoint
- **Health endpoints** - Comprehensive status reporting
- **Auto-restart capabilities** - Service recovery and notifications
- **Docker device mapping** - Proper /dev/net/tun configuration

### ✅ Documentation Updates
- **Monitoring guide** - Complete MONITORING.md documentation
- **Docker Compose** - Updated with device mapping requirements
- **Troubleshooting** - BusyBox-specific solutions

## Build and Release Process

### 1. Prerequisites
```bash
# Ensure Docker buildx is available
docker buildx version

# Setup multi-architecture builder (if not exists)
docker buildx create --name multiarch --use
```

### 2. Build the Fixed Image
```bash
# Build for multiple architectures
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f Dockerfile.fixed \
  -t magicalyak/nzbgetvpn:fixed \
  -t magicalyak/nzbgetvpn:latest-fixed \
  --push .

# Build and test locally first
docker build -f Dockerfile.fixed -t nzbgetvpn:test-fixed .
```

### 3. Testing Checklist

**Local Testing:**
```bash
# Test basic functionality
docker run --rm \
  --cap-add=NET_ADMIN \
  --device=/dev/net/tun \
  -e VPN_CLIENT=openvpn \
  nzbgetvpn:test-fixed \
  grep -n "sed -n" /root/healthcheck.sh

# Test health check compatibility
docker run --rm nzbgetvpn:test-fixed /root/healthcheck.sh --version
```

**Integration Testing:**
- [ ] VPN connection works with device mapping
- [ ] Health check reports proper IP addresses
- [ ] Prometheus metrics endpoint responds correctly
- [ ] Individual service checks show proper status
- [ ] Multi-architecture builds work on ARM64
- [ ] BusyBox grep commands execute without errors

### 4. Release Tags

Create the following tags:
- `magicalyak/nzbgetvpn:fixed` - Main fixed version
- `magicalyak/nzbgetvpn:latest-fixed` - Alternative latest fixed
- `magicalyak/nzbgetvpn:v1.0.0-fixed` - Version-specific fixed

### 5. Documentation Updates

**Update these files:**
- [ ] README.md - Add monitoring section
- [ ] MONITORING.md - Complete monitoring guide
- [ ] docker-compose.yml - Include device mapping
- [ ] .env.sample - Add monitoring variables
- [ ] TROUBLESHOOTING.md - BusyBox solutions

### 6. GitHub Release

**Create release with:**
- Tag: `v1.0.0-fixed`
- Title: "Fixed Version - BusyBox Compatibility & Enhanced Monitoring"
- Assets: Include build-fixed.sh and example configs

**Release Notes Template:**
```markdown
## 🎉 nzbgetvpn Fixed Version - v1.0.0

This release addresses BusyBox compatibility issues and enhances monitoring capabilities.

### ✅ What's Fixed
- **BusyBox grep compatibility** - Health checks now work on all Linux distributions
- **VPN interface detection** - Proper IP address extraction across platforms
- **Monitoring improvements** - Complete Prometheus integration
- **Device mapping** - Docker Compose includes required /dev/net/tun mapping

### 🚀 New Features
- **Enhanced health endpoints** - /health, /prometheus, /status, /metrics
- **Auto-restart capabilities** - Service recovery with notifications
- **Multi-architecture support** - AMD64, ARM64 with optimizations
- **Comprehensive monitoring** - Grafana dashboards and alerting

### 🐳 Quick Start
```bash
# Use the fixed image
docker run -d \
  --name nzbgetvpn \
  --cap-add=NET_ADMIN \
  --device=/dev/net/tun \
  -p 6789:6789 \
  -p 8080:8080 \
  magicalyak/nzbgetvpn:fixed
```

### 📊 Monitoring
- Health: http://localhost:8080/health
- Metrics: http://localhost:8080/prometheus
- Dashboard: http://localhost:8080/

### 🔧 Migration from Standard Version
1. Update docker-compose.yml: `image: magicalyak/nzbgetvpn:fixed`
2. Add device mapping: `devices: - /dev/net/tun`
3. Enable monitoring: `ENABLE_MONITORING=yes`

See [monitoring/docs/MONITORING_SETUP.md](monitoring/docs/MONITORING_SETUP.md) for complete setup guide.
```

### 7. Post-Release Tasks

**Update Docker Hub:**
- [ ] Update repository description
- [ ] Add monitoring tags/keywords
- [ ] Update README on Docker Hub

**Community Updates:**
- [ ] Update Reddit posts about the fixes
- [ ] Notify users who reported BusyBox issues
- [ ] Update relevant GitHub issue threads

## Rollback Plan

If issues are discovered:

```bash
# Revert to previous version
docker pull magicalyak/nzbgetvpn:latest

# Update compose files
sed -i 's/:fixed/:latest/g' docker-compose.yml
```

## Version History

| Version | Changes | Date |
|---------|---------|------|
| v1.0.0-fixed | BusyBox compatibility, enhanced monitoring | 2025-06-13 |
| latest | Original version with monitoring | 2025-06-11 |

## Support

For issues with the fixed version:
1. Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
2. Review [monitoring/docs/MONITORING_SETUP.md](monitoring/docs/MONITORING_SETUP.md) 
3. Open issue with "fixed-version" label 