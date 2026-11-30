# Changelog

All notable changes to nzbgetvpn will be documented in this file.

## [v26.3.3] - 2026-11-30

### Added
- **Opt-in auto-resume after a config-error pause** (`AUTO_RESUME_ON_CONFIG_ERROR=true`). When NZBGet's latest start logged "Pausing all activities due to errors in configuration" and it is still paused, the monitor lists every directory in `nzbget.conf`'s Paths section; once all of them read, it calls `resumedownload`, `resumepost` and `resumescan`. It waits `AUTO_RESUME_MIN_UPTIME` after the start, gives the directory check `AUTO_RESUME_PATH_TIMEOUT` (a hung NFS read is abandoned, not waited on), and records the start it resumed in `AUTO_RESUME_MARKER`, so it acts once per NZBGet start and a later manual pause stays. A stale NFS handle at process start paused NZBGet for 13 hours on 2026-11-15 and 30 hours on 2026-11-29, both times after the mount had recovered within minutes.
- `nzbgetvpn_nzbget_auto_resumes_total`, present only when auto-resume is on.

### CI
- `test-metrics-render.py` covers every outcome of the check (resumed, already resumed for this start, a new start, too soon, not paused, API down, resume refused, a directory still unreadable, a clean start paused by hand). `test-nzbget-status.sh` starts a real NZBGet with a file where its DestDir should be, checks it stays paused while that path is unreadable, resumes once it is a directory, and leaves a later manual pause alone.

## [v26.3.2] - 2026-11-16

### Added
- **Metrics for NZBGet's own state**: `nzbgetvpn_nzbget_download_paused`, `nzbgetvpn_nzbget_post_paused`, `nzbgetvpn_nzbget_scan_paused`, `nzbgetvpn_nzbget_download_rate_bytes`, `nzbgetvpn_nzbget_remaining_bytes` and `nzbgetvpn_nzbget_server_standby`, read from NZBGet's JSON-RPC `status` call on each scrape. NZBGet starts with everything paused when it finds an error in its configuration and never resumes by itself. On 2026-11-15 a stale NFS handle on `/downloads` at process start left it paused for 13 hours with 66 GB queued while `nzbgetvpn_healthy`, `nzbgetvpn_vpn_connected` and `nzbgetvpn_check{check="nzbget"}` all stayed at 1, because the web UI kept answering. The series are left out, not reported as 0, when the API does not answer.
- **`nzbgetvpn_nzbget_config_error`**: 1 when NZBGet's latest start logged "Pausing all activities due to errors in configuration". Read from the log files named by `LogFile` in `nzbget.conf`. It stays 1 until NZBGet restarts and is left out once the start line has rotated out of the logs.
- `NZBGET_RPC_URL` and `NZBGET_RPC_TIMEOUT`. `NZBGET_USER` / `NZBGET_PASS` are sent as basic auth when both are set; the default `AuthorizedIP=127.0.0.1` needs neither.

### CI
- `test-nzbget-status.sh` runs a real NZBGet in the image and checks every new series in the state it is meant to catch and after it clears: paused and resumed over JSON-RPC, paused with a queued nzb, started with a config error, and with NZBGet stopped. `test-metrics-render.py` covers the rendering, the status call and the log parsing.

## [v26.3.1] - 2026-10-28

### Updated
- **Base Image**: Updated to LinuxServer NZBGet v26.3-ls269 (from v26.3-ls267). Same NZBGet 26.3; Alpine package updates include libexpat 2.9.0 (CVE-2026-102633, CVE-2026-77214), c-ares 1.34.9, musl 1.2.6-r3, ca-certificates 20261020 and tzdata 2026e. No changes in this repo.

## [v26.3.0] - 2026-10-14

### Updated
- **Base Image**: Updated to LinuxServer NZBGet v26.3-ls267 (from v26.2-ls249). Moves NZBGet from the 26.2 to the 26.3 upstream release: hardened web auth token generation and unpack-dir symlink handling, fixes for segfaults and data races and a SkipWrite spin loop, per-feed certificate verification, and 7-Zip 26.02 / UnRAR 7.23. No changes in this repo.

## [v26.2.7] - 2026-10-08

### Fixed
- **The container had unrestricted network access until `vpn-setup.sh` ran**: the kill switch was first applied by cont-init 50. Before that, the base image's init, `01-ensure-vpn-config-dirs` and `02-vpn-provider-setup` ran on the empty, all-ACCEPT firewall that Docker and Kubernetes give a new container, and so did anything exec'd into it. NZBGet itself already waited for cont-init (v26.2.4), so its traffic was not exposed. On a Kubernetes restart, `kubectl exec ... curl https://ipinfo.io/ip` about 2s after the container started returned the host's public address. The image's entrypoint is now `early-killswitch`, which sets the INPUT, FORWARD and OUTPUT policies to DROP for IPv4 and IPv6 with only loopback allowed, then runs `/init`. `vpn-setup.sh` builds its rules from that state as before. Docker's embedded DNS server (127.0.0.11) is on loopback, so hostname VPN servers still resolve. Without `NET_ADMIN` it logs a warning and starts anyway, and `vpn-setup.sh` fails closed as before.

### Changed
- **`VPN_PROVIDER` downloads**: `02-vpn-provider-setup` now allows DNS (53) and HTTP(S) (80, 443) out for the duration of the script only, removing the rules on every exit path, so the provider's configs and API can still be reached before the tunnel exists.
- **linuxserver.io Docker mods**: `DOCKER_MODS` are downloaded by the base image's init, which now runs with the firewall locked, so they cannot be installed. Add packages in a derived image instead.

### CI
- `test-early-killswitch.sh` checks the policies, the loopback rules, the warning without `NET_ADMIN` and that the provider rules are removed. CI also checks that the built image's entrypoint is `early-killswitch`.

## [v26.2.6] - 2026-09-25

### Fixed
- **A failed `vpn-setup.sh` left the bootstrap rules in place**: a failed cont-init script does not stop the container, so NZBGet started on whatever firewall the script had reached. That could include the exceptions for the VPN servers, DNS to the configured nameservers on `eth0` and, on Docker networks, lookups through 127.0.0.11, which Docker 28 and later forward from the host. An EXIT trap now locks the firewall down to loopback only, with 127.0.0.11 dropped, whenever the script fails. The same approach transmissionvpn has used since v4.1.2-r7.

### Removed
- **`ARG VPN_USER` / `ARG VPN_PASS` in the Dockerfile**: they were copied into `ENV`, so credentials passed at build time would have been stored in the image. Nothing passed them, and the image default was empty. Set them at runtime as before, or use `FILE__VPN_USER` / `FILE__VPN_PASS` or `/config/openvpn/credentials.txt`. The two variables no longer appear in the image's default environment.

### CI
- `test-vpn-setup-bootstrap.sh` checks that a failed setup leaves only loopback open, including a Docker case that fails after the bootstrap DNS was opened.

## [v26.2.5] - 2026-09-25

### Fixed
- **Hostname VPN servers could not be resolved on Docker networks**: `vpn-setup.sh` flushed the whole nat and mangle tables before building the kill switch. On user-defined Docker networks (Compose's default), `/etc/resolv.conf` points at Docker's embedded DNS server, 127.0.0.11, which only works through the `DOCKER_OUTPUT` and `DOCKER_POSTROUTING` nat rules Docker adds inside the container. The flush removed them and Docker does not put them back, so every lookup failed and a hostname `remote` (every `VPN_PROVIDER=pia` config) or WireGuard `Endpoint` got no kill switch exception. The nat table is no longer touched, and only the mangle rules `vpn-setup.sh` adds itself (tagged `vpn-setup`) are removed on a rerun. Kubernetes was not affected. The bug predates v26.2.4. It only shows when the host's iptables and the image's use the same backend (nf_tables), which is the case on current distributions.
- **DNS through Docker's embedded server bypassed the kill switch**: since Docker 28, the embedded server forwards queries for the host's nameservers from the host's network namespace, outside the container's firewall and the tunnel. It is now used only while the VPN servers are resolved. After that, traffic to 127.0.0.11 is dropped. `--dns` servers, which Docker queries from inside the container, are allowed on `eth0` during that step. The OpenVPN up script already replaced `/etc/resolv.conf`. A WireGuard config without `DNS =` and without `NAME_SERVERS` now falls back to 1.1.1.1 and 8.8.8.8 through the tunnel, as OpenVPN does.

### Changed
- **Dockerfile defaults**: `ENV X=${X:-default}` only ever gave the default, since none of these variables is a build argument, and each line raised an `UndefinedVar` lint warning (35 in total). They are now plain `ENV X=default`. The image's environment is unchanged.

### CI
- `test-vpn-setup-bootstrap.sh` models the nat and mangle tables. New cases seed Docker's rules and resolv.conf for 127.0.0.11 (host nameserver and `--dns`), for OpenVPN at boot and on a rerun and for WireGuard. They check that Docker's rules survive, lookups get through during the bootstrap and 127.0.0.11 is closed afterwards.
- The Test workflow runs `docker buildx build --check` and fails on any warning. It also prints the image's default environment.

## [v26.2.4] - 2026-09-24

### Fixed
- **Watchdog VPN restarts could never succeed**: `restart_vpn` reruns `vpn-setup.sh`, where `ip route add $LAN_NETWORK` failed with "File exists" because the route was still there from boot. The script stopped (`set -e`) after setting the policies to DROP but before allowing the tunnel and the VPN servers, so OpenVPN could not reconnect and every tunnel failure lasted until `EXIT_ON_MAX_RESTARTS` replaced the container. The route is now set with `ip route replace`.
- **Kill switch opened while it was rebuilt**: `vpn-setup.sh` reset every policy to ACCEPT before flushing, so on each watchdog rerun NZBGet could reach the internet outside the tunnel until the policies went back to DROP, and a setup that failed in between (for example, missing credentials) left the container open. The policies now stay DROP throughout. While the kill switch is built, only loopback, the VPN servers and, when a server is a hostname, DNS to the nameservers in `/etc/resolv.conf` are allowed out. These rules are tagged and removed once the kill switch is in place. IPv6 is locked down at the same point.
- **Hostname VPN servers had no kill switch exception**: remotes and WireGuard endpoints were resolved after DNS on `eth0` was dropped and before the tunnel existed, so the lookup failed and no exception was added. They now resolve while the bootstrap DNS rule is open. OpenVPN starts after `vpn-setup.sh` has finished, so hostname remotes are pinned to the resolved addresses in `/tmp/config.ovpn`, and `remote-random-hostname` is removed.
- **Services started before the kill switch existed**: s6-overlay starts the user bundle in parallel with the cont-init scripts, so NZBGet, Privoxy, monitoring, the watchdog and the OpenVPN service could run on the container's open firewall until `vpn-setup.sh` locked it down. They now depend on `legacy-cont-init`.
- **Established connections could leave `eth0` after the tunnel dropped**: `-A OUTPUT -m state --state RELATED,ESTABLISHED -j ACCEPT` matched any interface, so a connection opened through the tunnel could continue over the default route once the tunnel's routes were gone. Established traffic is now accepted on any interface except `eth0`, and on `eth0` only in the reply direction (`--ctdir REPLY`), for IPv4 and IPv6.
- **OpenVPN restarted mid-setup on a watchdog restart**: s6 respawns OpenVPN as soon as the watchdog kills it, and `/tmp/vpn_setup_complete` was still there from boot, so the client started before the kill switch was rebuilt. The watchdog and `vpn-setup.sh` now remove the flag first. The watchdog then gives the tunnel up to `VPN_RESTART_VERIFY_TIMEOUT` seconds (default 60) to pass traffic, instead of checking once after 10 seconds.
- **WireGuard setup stopped on BusyBox grep**: the interface address check used `grep -oP`, which BusyBox does not support. The failed grep ended the script under `set -e`.

### CI
- `test-vpn-setup-bootstrap.sh` runs the real `vpn-setup.sh` and the OpenVPN s6 run script end to end with stubbed `iptables`, `ip`, `openvpn`, `wg-quick` and `nslookup`. After every OUTPUT change it checks that internet traffic cannot leave `eth0`. It covers boot, an in-place rerun with the LAN route already present, hostname remotes, WireGuard and a failed setup.
- `test-s6-dependencies.sh` compiles the s6-rc database and checks that the services start after cont-init.

## [v26.2.3] - 2026-09-24

### Fixed
- **Kill switch only allowed the first OpenVPN remote**: `vpn-setup.sh` added an OUTPUT exception for the first `remote` line and ignored the rest, so OpenVPN's fallback remotes (and any remote picked by `remote-random`) were dropped by the kill switch and could never connect. When the first server went away the tunnel stayed down. Every `remote` line now gets an exception, a hostname gets one for each IPv4 address it resolves to, and a missing port or protocol falls back to the config's global `port` and `proto` directives before OpenVPN's defaults (1194/udp). Protocols such as `tcp-client` and `udp4` map to `tcp` and `udp`.
- **Watchdog counted failures during startup**: the first auto-restart pass after boot ran before the tunnel and NZBGet were up and logged "VPN failure detected" and "NZBGet failure detected". The watchdog now waits for `/tmp/vpn_setup_complete` plus `AUTO_RESTART_STARTUP_GRACE` seconds (default 120) before counting anything. If setup never completes it starts counting after `AUTO_RESTART_SETUP_TIMEOUT` seconds (default 600) rather than idling forever.
- **Health checks ran twice under Docker**: the Dockerfile `HEALTHCHECK` ran the full `healthcheck.sh` every 30 seconds on top of the monitoring server's own runs. It now calls `/root/healthcheck-cached.sh`, which reports the cached result from `/tmp/nzbgetvpn_status.json` and only runs the full check when that result is missing, unreadable or older than `HEALTHCHECK_CACHE_MAX_AGE` seconds (default 90).

### Removed
- `root/vpn-monitor.sh`, `root/etc/services.d/vpn-monitor` and `root/vpn-killswitch.sh`. None of them were copied into the image, so they never ran. Removing them does not change the kill switch applied by `vpn-setup.sh`, and the auto-restart watchdog covers what the monitor was meant to do. `VPN_CHECK_INTERVAL` and `VPN_MAX_FAILURES` had no effect and are no longer documented.
- `docs/VPN_KILLSWITCH_SECURITY.md` and `docs/KILLSWITCH_VERIFICATION.md`, which described that monitor. The README now has a short, accurate description of the kill switch, and `test-killswitch.sh` no longer checks for the monitor service.

### CI
- New `Test` workflow on pull requests and pushes to `main`: runs `test-metrics-render.py`, then builds the image and runs `test-auto-restart.sh` and `test-healthcheck-cached.sh` inside it. The release workflow runs it before building and publishing.
- `test-dead-tunnel.sh` stays manual (about 10 minutes, needs `NET_ADMIN`). How to run it is in the README.

## [v26.2.2] - 2026-09-24

### Fixed
- **Auto-restart never ran under s6**: `root_s6/auto-restart/run` and `root_s6/monitoring/run` used `#!/usr/bin/env bash`, and s6-rc starts services with an empty environment, so `ENABLE_AUTO_RESTART=true` never reached the watchdog and it sat in `sleep infinity`. Both now use `with-contenv`.
- **Nothing ran the health check under Kubernetes**: only the Dockerfile `HEALTHCHECK` called `healthcheck.sh`, and Kubernetes ignores it, so `/tmp/nzbgetvpn_status.json` never existed. Every status-derived metric was missing and the watchdog had nothing to act on. The monitoring server now runs the health check every `HEALTH_CHECK_INTERVAL` seconds (default 30) and caches the result.
- **Watchdog gave up forever**: after `MAX_RESTART_ATTEMPTS` it logged "Maximum VPN restart attempts exceeded" and stopped trying while the web UI stayed up. It now exits the container with code 1 through s6-overlay (`/run/s6-linux-init-container-results/exitcode` plus `/run/s6/basedir/bin/halt`) so Docker or Kubernetes replaces it. Controlled by the new `EXIT_ON_MAX_RESTARTS` (default `true`).
- **Watchdog only watched the interface**: a tunnel whose interface kept its address but passed no traffic, or whose interface had disappeared (`missing`), never triggered a restart. It now acts on failed connectivity as well.
- **Restart counters reset on stale data**: the healthy streak counted re-reads of the same status file. Only a status written since the previous pass counts now, and counters reset per service after `HEALTHY_CHECKS_BEFORE_RESET` consecutive passing checks (default 5).
- **One dropped probe bounced the tunnel**: a restart now needs `RESTART_FAILURE_THRESHOLD` consecutive failed checks (default 3).
- **NZBGet restart used a path that does not exist**: `/run/s6/services/nzbget` is now `/run/service/svc-nzbget`, and the fallback that started a second, unsupervised NZBGet as root is gone.
- **Restart verification read an old status file**: after a restart the watchdog now runs the health check again before deciding.
- **Connectivity probe conflated DNS with the tunnel**: it pinged `HEALTH_CHECK_HOST` (`google.com`) once. It now uses the transmissionvpn probe: three packets to `VPN_PROBE_HOST` (default `1.1.1.1`), then `VPN_PROBE_HOST_FALLBACK` (default `9.9.9.9`), bound to the VPN interface. `HEALTH_CHECK_HOST` is still used for the DNS check.
- **Skipped checks reported as passing**: a disabled connectivity check or an unconfigured news server reported `success`. They now report `skipped` and are left out of the metrics.

### Added
- Prometheus gauges `nzbgetvpn_healthy`, `nzbgetvpn_vpn_connected` (traffic passes through the tunnel) and `nzbgetvpn_vpn_interface_up` (interface up with an address, which does not imply traffic), plus `nzbgetvpn_health_check_timestamp_seconds`. A result older than `HEALTH_STATUS_MAX_AGE` (default 180s) reports unhealthy and disconnected.
- `nzbgetvpn_response_time_seconds{check}` and `nzbgetvpn_success_rate_percent{check}` are now always emitted. Previously they depended on `METRICS_ENABLED=true` (off by default) and on the status file existing, so they never appeared. Success rate covers the last `SUCCESS_RATE_WINDOW` runs (default 20).
- `test-metrics-render.py`, `test-auto-restart.sh` and `test-dead-tunnel.sh` (end to end against a real container, simulating a dead tunnel with `iptables -I OUTPUT -o tun0 -j DROP`).

### Changed
- `/metrics` now returns Prometheus text; the JSON history moved to `/metrics.json` (also `/metrics?format=json`). `/prometheus` still works.
- `nzbgetvpn_response_time_seconds` is the latest duration per check and no longer carries a `stat` label.
- `nzbgetvpn_health_check` is kept as a deprecated alias of `nzbgetvpn_healthy`.
- Scrapes no longer call `ifconfig.me`; the external IP comes from the latest health check.
- `ENABLE_MONITORING=no` now takes effect (it was also lost without `with-contenv`) and idles the service instead of letting s6 restart it every second.

## [v26.2.1] - 2026-06-22

### Added
- **Docker secrets support for VPN credentials**: `find_vpn_credentials` now reads `FILE__VPN_USER` and `FILE__VPN_PASS` (paths to secret files) as the highest-priority credential source, ahead of the `VPN_USER`/`VPN_PASS` environment variables and the on-disk credentials file. Brings credential handling to parity with the transmissionvpn sibling image so the same secret-mounting patterns work across both.

## [v26.2.0] - 2026-06-19

### Updated
- **Base Image**: Updated to LinuxServer NZBGet v26.2-ls249 (from v26.1-ls248). Moves NZBGet from the 26.1 to the 26.2 upstream release plus the linuxserver baselayer rebuild; no changes in this repo.

## [v26.1.5] - 2026-06-17

### Updated
- **Base Image**: Updated to LinuxServer NZBGet v26.1-ls248 (from v26.1-ls247). Picks up one upstream baselayer rebuild worth of package/security updates; no NZBGet version change.

### CI
- Brought GitHub Actions workflows up to date with the transmissionvpn sibling repo (resolves dependabot PRs #23–27): `actions/checkout` v5→v6, `actions/upload-artifact` v4→v7, `actions/download-artifact` v4→v8, `docker/setup-buildx-action` v3→v4, `docker/setup-qemu-action` v3→v4, `docker/login-action` v3→v4, `docker/metadata-action` v5→v6, `docker/build-push-action` v6→v7, `aquasecurity/trivy-action` 0.35.0→0.36.0.

## [v26.1.4] - 2026-06-10

### Updated
- **Base Image**: Updated to LinuxServer NZBGet v26.1-ls247 (from v26.1-ls244). Picks up three upstream baselayer rebuilds worth of package/security updates; no NZBGet version change.

### Fixed
- Corrected the stale `org.opencontainers.image.base.name` label, which still referenced `v26.1-ls238` after prior base bumps.

## [v26.1.3] - 2026-05-24

### Updated
- **Base Image**: Updated to LinuxServer NZBGet v26.1-ls244 (from v26.1-ls238). Picks up upstream baselayer rebuilds; no NZBGet version change.

## [v26.1.2] - 2026-05-03

### Fixed
- **iptables flush no longer wipes WireGuard / OpenVPN PostUp rules**: `vpn-setup.sh` now resets policies to ACCEPT and flushes `INPUT/FORWARD/OUTPUT/nat/mangle` *before* bringing the tunnel up, then re-applies the strict-DROP killswitch policies after. Previously the flush ran *after* `wg-quick up` / `openvpn`, which discarded any iptables rules installed by `PostUp =` hooks in user-supplied WireGuard configs (or `up` scripts in OpenVPN configs) — common in provider-supplied templates. The killswitch end-state is unchanged (default DROP, explicit ACCEPT for tunnel interface, server endpoint, loopback, established/related, configured UI ports, optional `LAN_NETWORK` / `ADDITIONAL_PORTS`).

### Security
- **IPv6 killswitch added**: `vpn-setup.sh` now sets `ip6tables -P INPUT/OUTPUT/FORWARD DROP` with explicit ACCEPT for loopback and established/related connections only. Closes a real leak: if the host advertised an IPv6 default route, IPv6 traffic could egress on `eth0` outside the tunnel because no `ip6tables` rules were applied. Soft-fails on kernels without `CONFIG_IP6_NF_IPTABLES`.

## [v26.1.1] - 2026-05-02

### Fixed
- **WireGuard DNS resolution**: `wg-quick` shells out to `resolvconf` when processing the `DNS = ...` line in WireGuard configs. Without `openresolv` installed that step failed, leaving the tunnel partially up and the killswitch blocking everything else, presenting as ping/DNS dead. Added `openresolv` to the Alpine package list so `wg-quick` can update `/etc/resolv.conf` properly.
- **OpenVPN s6 log spam**: The OpenVPN s6 run script returned exit 111 when `VPN_CLIENT` was not `openvpn`, but the service is registered as a longrun, so s6-supervise respawned it and reprinted the disabled message in a tight loop. Mirrored the flag-file pattern from `privoxy/run` to silence the message after the first run.

### Documentation
- **Privoxy two-step enable**: Expanded the README so the `ENABLE_PRIVOXY=yes` env requirement is explicit alongside the port mapping. The previous wording made it easy to assume publishing port 8118 was sufficient.

## [v26.0.1] - 2026-03-08

### Fixed
- **Preserve custom paths on restart**: Path settings (MainDir, DestDir, InterDir, etc.) configured through the NZBGet UI are no longer overwritten when the container restarts. The init script now only sets defaults for paths that haven't been configured yet. Fixes #20.

### Updated
- **Base Image**: Updated to LinuxServer NZBGet v26.0-ls233 (from v26.0-ls231)

## [v26.0.0] - 2026-02-15

### Updated
- **Base Image**: Updated to LinuxServer NZBGet v26.0-ls231 (from v25.4-ls225)

### Upstream Changes (NZBGet v26.0)
- Major NZBGet version bump from v25.4 to v26.0

## [v25.4.4] - 2026-01-07

### Fixed
- **VPN Kill Switch Deadlock**: Fixed ip rule/route commands failing on container restart due to "File exists" errors. With set -e enabled, these failures caused the vpn-setup.sh script to exit before adding VPN server exception rules, resulting in a kill switch deadlock where the VPN couldn't connect.

## [v25.4.2] - 2025-12-17

### Base Image Update
- Updated to LinuxServer NZBGet v25.4-ls224 (from ls221)

### Upstream Changes (LinuxServer)
- TLS 1.3 cipher suite support
- Web UI search bar improvements for small screens
- Fixes for Scan script API
- RSS feed category handling improvements
- JSON value parsing updates

## [v25.3.4] - 2025-09-20

### 🔄 Revert USER Directive Changes

#### Critical Fix
- **Removed USER directive**: Was breaking s6-overlay initialization
- **Restored v25.3.1 approach**: No USER directive, proper functionality
- **Kept security updates**: Base image and package updates retained

#### Why This Change
- LinuxServer's s6-overlay REQUIRES root to initialize
- USER directive prevents proper container startup
- PUID/PGID mechanism already provides non-root execution
- v25.3.1 had an A score without USER directive

#### Technical Details
- s6-overlay handles privilege dropping via PUID/PGID
- More flexible than fixed USER directive
- Docker Scout's "no non-root user" is a false positive for s6 containers
- Container services DO run as non-root (PUID/PGID)

#### Expected Outcome
- Container functionality restored
- Docker Scout score should return to A (as in v25.3.1)
- Full backward compatibility maintained

## [v25.3.3] - 2025-09-20

### 🔒 Docker Scout Compliance Fixes

#### Policy Compliance
- **Fixed non-root user declaration**: USER directive is now the final instruction
- **Supply chain attestation**: Enhanced build process with proper attestation
- **Removed problematic SUID/SGID stripping**: Prevents breaking system binaries
- **Proper user permissions**: Using LinuxServer's abc user (uid 911)

#### Technical Improvements
- USER abc is now the last directive in Dockerfile (Scout requirement)
- Removed back-and-forth USER switching that confused Scout
- Enhanced manifest creation with --append flag
- Maintains full s6-overlay compatibility

#### Docker Scout Score
- Fixes "No default non-root user found" violation
- Addresses supply chain attestation requirements
- Should improve from D grade to B or better

## [v25.3.2] - 2025-09-20

### 🔒 Additional Security Hardening

#### Docker Scout Compliance
- **Explicit non-root user**: Added USER directive for Docker Scout compliance
- **SUID/SGID removal**: Stripped unnecessary privilege bits from binaries
- **Package cleanup**: Removed wget and other potentially vulnerable packages
- **Temporary file cleanup**: Enhanced cleanup of /tmp and /var/tmp

#### Security Improvements
- Added explicit non-root user (uid/gid 1000) while maintaining s6-overlay compatibility
- Removed SUID/SGID bits from binaries that don't require elevated privileges
- Enhanced cleanup of temporary files and caches
- Removed unnecessary packages to reduce attack surface

#### Technical Details
- LinuxServer's s6-overlay still handles privilege dropping via PUID/PGID
- USER directive satisfies Docker Scout's non-root user policy
- Maintains full backward compatibility with existing deployments

## [v25.3.1] - 2025-09-20

### 🔒 Security Update & Version Alignment

#### Base Image Update
- **Updated to NZBGet v25.3**: Upgraded from v25.0 to v25.3 (LinuxServer build ls213)
- **Security patches**: Fixes 3 vulnerabilities identified by Docker Scout
- **Improved Docker Scout score**: From D to improved security rating
- **Package updates**: All Alpine packages updated to latest security patches

#### Version Alignment
- **New versioning scheme**: Now follows actual NZBGet version in base image
- **Version jump**: From v25.0.44 to v25.3.1 to match NZBGet v25.3
- **Future versioning**: Will track LinuxServer's NZBGet updates

### 🛡️ Security Improvements
- Added `apk upgrade` to update all packages for security
- Base image update includes latest CVE fixes
- Reduced attack surface with updated dependencies

## [v25.0.44] - 2025-09-20

### 🔒 Enhanced VPN Kill Switch Security
- **Strict Kill Switch Implementation**: Multi-layer protection against data leaks
  - ✅ **Default DROP Policies**: All iptables chains (INPUT, FORWARD, OUTPUT) set to DROP
  - ✅ **DNS Leak Prevention**: Blocks all DNS queries on eth0, only allows through VPN
  - ✅ **Active VPN Monitoring**: Service that stops NZBGet if VPN connection fails
  - ✅ **Automatic Recovery**: NZBGet restarts when VPN connection is restored
  - ✅ **Configurable Health Checks**: VPN_CHECK_INTERVAL and VPN_MAX_FAILURES options

### 🛡️ Security Improvements
- **Multi-Layer Protection**: Comprehensive kill switch with multiple fail-safes
  - Strict firewall rules with default deny policies
  - Packet logging for blocked traffic (when DEBUG=true)
  - Automatic service shutdown on VPN failure
  - DNS leak prevention on all interfaces
  - VPN connection monitoring every 30 seconds (configurable)

### 📚 Documentation Updates
- **New Documentation**: Comprehensive guides for security and versioning
  - Added VERSIONING.md for version strategy
  - Added DOCKER_BUILD_SETUP.md for build configuration
  - Added VPN_KILLSWITCH_SECURITY.md for security features
  - Added kill switch verification tools and test scripts
  - Reorganized documentation structure

### 🔧 Infrastructure Improvements
- **Docker Hub Configuration**: Streamlined build and deployment
  - Disabled Docker Hub Autobuild (GitHub Actions handles all builds)
  - Added Docker Scout configuration for vulnerability scanning
  - Configured immutable version tags for security
  - Removed duplicate scheduled build workflow

### 🐛 Fixes
- Fixed Docker Scout health score warnings
- Fixed GitHub Actions workflow permissions for security scanning
- Resolved potential security vulnerabilities in base image

## [v25.0.39] - 2025-01-27

### 🚀 GitHub Actions Workflow Rate Limiting Fixes
- **Fixed GHCR Rate Limiting Issues**: Comprehensive fixes for workflow failures
  - ✅ **Retry Logic with Exponential Backoff**: Added robust retry mechanism for GHCR pushes (up to 5 attempts)
  - ✅ **Rate Limit Monitoring**: Pre-push rate limit checking using GitHub API
  - ✅ **Graceful Degradation**: Workflow continues if GHCR fails but Docker Hub succeeds
  - ✅ **Enhanced Error Handling**: Improved error reporting and workflow resilience
  - ✅ **Registry Operation Delays**: Added strategic delays between registry operations

### 🔧 Workflow Reliability Improvements
- **Separate Scheduled Builds**: Created `scheduled-build.yml` for routine builds
  - Docker Hub only pushes to avoid GHCR rate limits on automated builds
  - GHCR reserved for tagged releases only
  - Nightly builds with `nightly-YYYYMMDD` tags
  - Reduced registry load with targeted build strategy
- **Enhanced Image Inspection**: Improved image verification with conditional GHCR checks
- **Better Error Recovery**: Workflows no longer fail completely due to GHCR rate limiting

### 🎯 Production Deployment Strategy
- **Primary Registry Focus**: Docker Hub as primary registry with GHCR as secondary
- **Rate Limit Mitigation**: Strategic delays and retry logic prevent 429 errors
- **Workflow Resilience**: Builds continue even if secondary registry fails
- **Enhanced Monitoring**: Better visibility into rate limiting and registry status

## [v25.0.38] - 2025-06-15

### 🏠 Home Assistant Integration
- **Complete Home Assistant Integration**: Production-ready monitoring dashboard
  - ✅ **REST Sensors**: Comprehensive sensor configuration for health and status endpoints
  - ✅ **Template Sensors**: Individual health checks and system metrics extraction
  - ✅ **Binary Sensors**: True/false states for easy automation and alerting
  - ✅ **Smart Notifications**: Automated alerts for health issues, VPN disconnections, IP leaks
  - ✅ **Two Dashboard Options**: Simple (built-in cards) and Advanced (custom components)
  - ✅ **Comprehensive Documentation**: Complete setup guide with troubleshooting

### 🚀 Production Deployment Success
- **Live Deployment Verification**: Successfully deployed and tested on rocky.gamull.com
  - ✅ **Fixed psutil Dependencies**: Resolved Python module issues in production
  - ✅ **Systemd Service Integration**: Proper integration with existing systemd service
  - ✅ **All Endpoints Operational**: Health, status, metrics, and NZBGet web interface
  - ✅ **Enhanced Monitoring Active**: All health checks operational and reporting

### 📊 Real-Time Monitoring Features
- **Professional Dashboard Components**: Beautiful, functional Home Assistant cards
  - 🎨 **Color-Coded Status Indicators**: Visual health status with state-based coloring
  - 📈 **Historical Graphs**: Health status trends over time
  - 🔄 **Quick Action Buttons**: Direct access to metrics, NZBGet, and refresh functions
  - 📱 **Mobile-Friendly Design**: Responsive layout for all devices
  - ⚡ **Real-Time Updates**: 30-second health polling, 60-second status updates

### 🔔 Intelligent Alerting System
- **Smart Notification Logic**: Configurable alerts with false-positive prevention
  - 🚨 **Health Alerts**: Container unhealthy state notifications (2-minute delay)
  - 🔌 **VPN Disconnection Alerts**: Immediate VPN interface down notifications
  - 🛡️ **IP Leak Detection**: Critical priority alerts for external IP changes
  - 📧 **Multiple Notification Services**: Discord, Telegram, Mobile App support

### 🌐 Live Production Endpoints
- **Verified Working Endpoints**: All services operational on rocky.gamull.com
  - **Health**: `http://rocky.gamull.com:8081/health` - Comprehensive health status
  - **Status**: `http://rocky.gamull.com:8081/status` - Detailed system information  
  - **Metrics**: `http://rocky.gamull.com:8081/metrics` - Performance metrics
  - **NZBGet**: `http://rocky.gamull.com:6790` - NZBGet web interface

### 📚 Enhanced Documentation
- **Complete Home Assistant Guide**: Professional documentation with examples
  - 🚀 **Quick Setup Guide**: Step-by-step configuration instructions
  - 📊 **Sensor Reference**: Complete table of all available sensors and their values
  - 🎨 **Dashboard Examples**: Multiple Lovelace card configurations
  - 🔧 **Troubleshooting Section**: Common issues and solutions
  - 🔗 **Integration Examples**: Discord, Telegram, Mobile App notifications

## [v25.0.37] - 2025-01-27

### 🔍 Comprehensive Health Check System
- **Enhanced Health Monitoring**: Complete overhaul based on transmissionvpn approach
  - ✅ **Configurable IP leak detection** with external IP monitoring and change tracking
  - ✅ **DNS leak detection** with DNS server change monitoring and alerts
  - ✅ **VPN connectivity testing** with actual network validation through VPN tunnel
  - ✅ **News server connectivity** validation for Usenet server access
  - ✅ **Enhanced NZBGet monitoring** with JSON-RPC API validation
  - ✅ **System resource monitoring** with CPU, memory, disk, and network metrics

### ⚙️ Advanced Health Check Configuration
- **Environment Variable Control**: Complete customization of all health checks
  - `CHECK_DNS_LEAK=true/false` - Monitor DNS server changes
  - `CHECK_IP_LEAK=true/false` - Monitor external IP changes  
  - `CHECK_VPN_CONNECTIVITY=true/false` - Test VPN tunnel connectivity
  - `CHECK_NEWS_SERVER=true/false` - Test Usenet server access
  - `HEALTH_CHECK_HOST=google.com` - Configurable connectivity test host
  - `HEALTH_CHECK_TIMEOUT=10` - Configurable timeout for operations
  - `EXTERNAL_IP_SERVICE=ifconfig.me` - Configurable IP detection service
  - `METRICS_ENABLED=true/false` - Enable detailed metrics collection

### 📊 Enhanced Health Status System
- **Multiple Health Status Levels**: Intelligent health classification
  - **healthy** (green) - All checks passed
  - **warning** (yellow) - Non-critical issues (news server, IP changes)
  - **degraded** (orange) - Important issues (DNS, VPN connectivity)
  - **unhealthy** (red) - Critical issues (NZBGet down, VPN interface down)
- **Detailed Exit Codes**: Specific exit codes for different failure scenarios (0-8)
- **Comprehensive Status File**: JSON status with configuration and check details

### 🛡️ Security & Leak Detection
- **IP Leak Monitoring**: Track external IP changes to detect VPN disconnections
- **DNS Leak Detection**: Monitor DNS server changes to prevent DNS leaks
- **VPN Tunnel Validation**: Active network testing through VPN interface
- **Historical Tracking**: Store previous IPs and DNS servers for comparison

### 📖 Comprehensive Documentation
- **New HEALTHCHECK_OPTIONS.md**: Complete configuration guide with examples
  - Quick setup examples for different use cases
  - Detailed configuration tables and options
  - Health status level explanations
  - Testing and troubleshooting guides
  - Security considerations and best practices
- **Enhanced README.md**: New health check section with configuration examples
- **Updated Monitoring Documentation**: Integration of health check features

### 🔧 Technical Improvements
- **Smart VPN Interface Detection**: Auto-detection of tun0/wg0 interfaces
- **Improved Error Handling**: Better logging and error recovery throughout
- **Enhanced Metrics Collection**: Response times, success rates, and system metrics
- **Fixed Logging Issues**: Prevented debug output from interfering with function returns
- **Multiple IP Service Fallbacks**: Redundant external IP detection services
- **Enhanced Timeout Handling**: Configurable timeouts for all network operations

## [v25.0.36] - 2025-01-27

### 🧹 Clean Docker Hub Release Strategy
- **Simplified Tagging Strategy**: Complete overhaul of Docker Hub tagging for clean releases
  - ✅ **Only Version Tags**: Removed all branch-based tags (main, main-xxxx) from Docker Hub
  - ✅ **Release-Only Builds**: Only trigger builds on version tag pushes (v*)
  - ✅ **Clean Tag Set**: v25.0.36, 25.0.36, v25.0, 25.0, v25, 25, latest, stable
  - ❌ **No Development Tags**: No more clutter with SHA-based or branch tags
  - 🎯 **Predictable Releases**: Users get consistent, clean version tags

### 🔧 GitHub Actions Workflow Improvements
- **Fixed "Invalid Reference Format" Errors**: Comprehensive workflow debugging and fixes
  - Enhanced conditional expressions in docker/metadata-action tags
  - Added explicit event_name checks for all tag types
  - Comprehensive tag validation to catch invalid references early
  - Safety checks for JSON parsing in manifest creation steps
  - Improved error handling and debugging output for troubleshooting

### 🚀 Workflow Optimization
- **Streamlined Build Process**: Simplified workflow for better reliability
  - Removed unnecessary credential validation steps
  - Eliminated complex conditional logic that caused issues
  - Focused workflow on release builds only
  - Removed scheduled builds and PR builds for Docker Hub
  - Maintained GHCR support for development if needed

### 📋 Simple Version Tag Workflow
- **Backup Tagging System**: Added simple-version-tags.yml workflow
  - Ensures version tags are always created even if main workflow has issues
  - Waits for main build completion then creates version tags
  - Provides redundancy for critical version tag creation
  - Manual fallback for version tag generation

### 🎯 User Experience Improvements
- **Cleaner Docker Hub Repository**: Professional appearance with only release versions
- **Faster Builds**: No unnecessary builds on development commits
- **Predictable Tagging**: Clear, consistent version tag patterns
- **Better Documentation**: Updated integration guides for existing monitoring setups

### 🔗 Enhanced Monitoring Integration
- **Existing Infrastructure Support**: Comprehensive guides for integrating with existing setups
  - Step-by-step Prometheus configuration for adding nzbgetvpn metrics
  - Container discovery commands for different Docker environments
  - Grafana dashboard import process for existing instances
  - Ready-to-use alerting rules for existing Prometheus setups
  - Network connectivity troubleshooting across Docker networks

## [v25.0.34] - 2025-01-27

### 🔗 Monitoring Integration Enhancements
- **New Integration Option**: Added comprehensive guide for existing Prometheus & Grafana setups
  - 📋 Step-by-step Prometheus configuration for adding nzbgetvpn metrics
  - 🎯 Container discovery commands for different Docker environments
  - 📊 Grafana dashboard import process for existing instances
  - 🔔 Ready-to-use alerting rules for existing Prometheus alert managers

### 🛠️ Configuration Improvements
- **Fixed Prometheus Configuration**: Removed incorrect `params` section from prometheus.yml
  - Eliminated unnecessary `format: ['prometheus']` parameter
  - Streamlined scraping configuration for better reliability
  - Improved compatibility with standard Prometheus setups

### 📚 Enhanced Documentation
- **Updated README.md**: Added "Option 0" for existing infrastructure integration
  - Quick start guide for users with existing monitoring
  - Clear separation between new deployments and integrations
  - Improved user experience for different deployment scenarios
- **Comprehensive Integration Guide**: Detailed troubleshooting for common integration issues
  - Network connectivity solutions across Docker networks
  - Dashboard data troubleshooting steps
  - Container accessibility fixes for different setups

### 🎯 User Experience Improvements
- **Flexible Deployment Options**: Three clear monitoring paths
  - Option 0: Integration with existing Prometheus/Grafana (minimal overhead)
  - Option 1: Complete Prometheus stack (new deployments)
  - Option 2: Complete InfluxDB stack (alternative approach)
- **Professional Integration**: Follows monitoring best practices for multi-service environments

## [v25.0.33] - 2025-01-27

### 🧹 Repository Consolidation & Cleanup
- **Eliminated Documentation Redundancy**: Removed redundant `MONITORING.md` from root
  - Consolidated monitoring documentation into comprehensive guide
  - Updated all references to point to `monitoring/docs/MONITORING_SETUP.md`
  - Streamlined documentation hierarchy for better user experience

### 🗂️ File Structure Optimization
- **Removed System Files**: Cleaned up `.DS_Store` files and improved `.gitignore`
  - Added macOS system files, Thumbs.db, and other OS artifacts to `.gitignore`
  - Removed committed system files from repository
- **Removed Unused Development Data**: Cleaned up `test_data/` directory
  - Removed leftover development artifacts not referenced anywhere
  - Reduced repository size and complexity

### 📚 Enhanced Documentation Structure
- **Streamlined Monitoring Guides**: Improved documentation hierarchy
  - `monitoring/README.md` - Quick start and overview
  - `monitoring/docs/MONITORING_SETUP.md` - Comprehensive setup guide
  - Fixed all broken references and links across documentation
- **Improved User Experience**: Clearer paths for both simple and advanced deployments
  - Fast deployment: `docker-compose up -d` or `make run`
  - Advanced monitoring: Complete guide in monitoring directory
  - Preserved all customization options for power users

### 🎯 Repository Goals Achieved
- **Single Container Focus**: Maintained unified Docker container approach
- **Simple Deployment**: Quick start options preserved and improved
- **Advanced Customization**: All configuration options and monitoring stacks retained
- **Clean Structure**: Eliminated redundancy while preserving functionality

## [v25.0.32] - 2025-01-27

### 🎨 Beautiful Monitoring Dashboard Overhaul
- **Completely Redesigned Grafana Dashboard**: Professional, modern interface
  - 🎨 Beautiful dark theme with color-coded status indicators
  - 📊 Real-time health status with visual background colors
  - ⏱️ Container uptime tracking and system resource monitoring
  - 🌐 External IP (VPN) display with proper labeling
  - 📈 Historical trend analysis and performance metrics
  - 🎯 Individual health check status table with color coding

### 🚀 Enhanced Monitoring Server
- **Comprehensive Metrics Addition**: Extended monitoring capabilities
  - System metrics: CPU usage, memory usage, load average
  - Container metrics: Start time, uptime, external IP tracking
  - Enhanced Prometheus metrics with proper labels and help text
  - Improved error handling and logging throughout

### 📚 Documentation Excellence
- **Complete MONITORING_SETUP.md Rewrite**: Professional documentation
  - 📝 Step-by-step setup guides with clear sections and emojis
  - 🎯 Feature highlights of enhanced dashboards
  - 🔔 Alerting configuration examples and best practices
  - 🛡️ Security considerations and production deployment guides
  - 🔧 Comprehensive troubleshooting section

### 🔧 Technical Improvements
- **Enhanced Prometheus Configuration**: Better scraping strategy
- **Improved Dashboard UX**: 30-second auto-refresh, helpful descriptions
- **Mobile-Friendly Design**: Responsive dashboard that works on all devices
- **Professional Monitoring**: Production-ready monitoring stack

## [v25.0.31] - 2025-01-27

### 🚀 Docker Hub & CI/CD Improvements
- **Enhanced GitHub Actions Workflows**: Comprehensive Docker Hub tagging strategy
  - Added `stable` tag for production deployments
  - Added date-based tags (`YYYYMMDD`) for scheduled builds  
  - Added SHA-based tags (`main-<sha>`) for traceability
  - Improved OCI labels with source, documentation, and version info
- **New Release Candidate Workflow**: Build and test RC images before releases
- **Scheduled Builds**: Daily builds at 2 AM UTC for security patches
- **Tag Validation Workflow**: Validate tagging strategy without building images
- **Multi-Registry Support**: Enhanced support for Docker Hub + GitHub Container Registry

### 📚 Documentation Updates
- **Docker Hub Improvements Guide**: Comprehensive documentation of new tagging strategy
- **Updated Tag Matrix**: Clear documentation of all available tags and when they're created
- **Improved Workflow Documentation**: Better error handling and debugging information

### 🔧 Technical Enhancements
- **Better Error Handling**: Enhanced credential validation in workflows
- **Improved Conditional Logic**: Optimized builds for different trigger types
- **Enhanced Metadata**: More comprehensive OCI image labels

## [v25.0.30] - 2025-06-15

### 📖 Documentation
- **CRITICAL FIX**: Updated documentation to clarify VPN credentials file naming
  - Container expects `/config/openvpn/credentials.txt` (not `.conf`)
  - Added credentials file vs environment variable options to README.md
  - Updated .env.sample with both authentication methods
  - Fixed TROUBLESHOOTING.md examples to use correct filename
- **Security Enhancement**: Documented credentials file as recommended method over environment variables

### 🔧 Background
- Discovered inconsistency between container code (expects `credentials.txt`) and user configurations (often used `credentials.conf`)
- This caused VPN authentication failures that were difficult to diagnose
- Container will now work with either filename for backward compatibility

## [v25.0.29] - 2025-01-19

### Fixed ✅
- **Health monitoring "unknown" status** - All checks now show meaningful values
- **BusyBox compatibility** - Replaced `grep -oP` with `sed -n` for universal compatibility  
- **News server detection** - Now reads directly from NZBGet config file
- **Status file creation** - Fixed jq commands to properly parse metrics JSON array

### Technical Changes
- Line 163: `grep -oP 'inet \K[^/]+'` → `sed -n "s/.*inet \([0-9.]*\).*/\1/p"`
- Lines 303-306: Fixed status file creation to use proper jq array selectors
- News server check: Modified to read from `/config/nzbget.conf` instead of env vars
- Cross-platform: Works on x86_64, ARM64, Raspberry Pi, all Linux distributions

### Repository Cleanup
- Removed `Dockerfile.fixed` (no longer needed)
- Removed `build-fixed.sh` (fixes integrated into main code)
- Updated documentation to reflect working status
- Enhanced troubleshooting guides

### Expected Health Response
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

### Benefits
- **Out-of-the-box functionality** - Health monitoring works immediately
- **No configuration required** - Auto-detects news servers from NZBGet
- **Better observability** - Accurate status for dashboards and alerting
- **Universal compatibility** - Same functionality across all architectures 