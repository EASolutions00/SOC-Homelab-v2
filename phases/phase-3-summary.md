# Phase 3 — Core SOC Services

## Objective

Build and configure the three blue-team backend servers: Wazuh SIEM (SOC-01), Velociraptor DFIR (IR-01), and BookStack documentation (DOC-01). All three sit on the Home LAN (vmbr0) for direct management access.

---

## Step 3A — Build SOC-01

### VM Specifications

| Setting | Value |
|---------|-------|
| VM ID | 110 |
| Name | SOC-01 |
| OS | Ubuntu Server 24.04 LTS |
| BIOS | SeaBIOS |
| CPU | 4 cores, host type |
| RAM | 8192 MiB |
| Disk | 80 GiB on local-lvm (NVMe), VirtIO Block, Write back cache, Discard on, IO Thread on |
| Network | vmbr0 (Home LAN), VirtIO |
| QEMU Agent | Enabled |

### Network Configuration

| Setting | Value |
|---------|-------|
| IP | 192.168.58.60/24 (static) |
| Gateway | 192.168.58.1 |
| DNS | 8.8.8.8, 8.8.4.4 |
| Hostname | SOC-01 |
| Username | socadmin |

### Post-Install Verification
- [x] IP: 192.168.58.60/24 confirmed
- [x] Gateway: 192.168.58.1 confirmed
- [x] DNS: ping google.com successful
- [x] Hostname: SOC-01 confirmed
- [x] apt update && apt upgrade completed
- [x] QEMU Guest Agent installed and running
- [x] ISO detached

---

## Step 3B — Build IR-01

### VM Specifications

| Setting | Value |
|---------|-------|
| VM ID | 120 |
| Name | IR-01 |
| OS | Ubuntu Server 24.04 LTS |
| BIOS | SeaBIOS |
| CPU | 2 cores, host type |
| RAM | 4096 MiB |
| Disk | 40 GiB on local-lvm (NVMe), VirtIO Block, Write back cache, Discard on, IO Thread on |
| Network | vmbr0 (Home LAN), VirtIO |
| QEMU Agent | Enabled |

### Network Configuration

| Setting | Value |
|---------|-------|
| IP | 192.168.58.61/24 (static) |
| Gateway | 192.168.58.1 |
| DNS | 8.8.8.8, 8.8.4.4 |
| Hostname | IR-01 |
| Username | iradmin |

### Post-Install Verification
- [x] IP: 192.168.58.61/24 confirmed
- [x] Gateway: 192.168.58.1 confirmed
- [x] DNS: ping google.com successful
- [x] Hostname: IR-01 confirmed
- [x] apt update && apt upgrade completed
- [x] QEMU Guest Agent installed and running
- [x] ISO detached

---

## Step 3C — Build DOC-01

### VM Specifications

| Setting | Value |
|---------|-------|
| VM ID | 130 |
| Name | DOC-01 |
| OS | Ubuntu Server 24.04 LTS |
| BIOS | SeaBIOS |
| CPU | 2 cores, host type |
| RAM | 2048 MiB |
| Disk | 20 GiB on local-lvm (NVMe), VirtIO Block, Write back cache, Discard on, IO Thread on |
| Network | vmbr0 (Home LAN), VirtIO |
| QEMU Agent | Enabled |

### Network Configuration

| Setting | Value |
|---------|-------|
| IP | 192.168.58.62/24 (static) |
| Gateway | 192.168.58.1 |
| DNS | 8.8.8.8, 8.8.4.4 |
| Hostname | DOC-01 |
| Username | docadmin |

### Post-Install Verification
- [x] IP: 192.168.58.62/24 confirmed
- [x] Gateway: 192.168.58.1 confirmed
- [x] DNS: ping google.com successful
- [x] Hostname: DOC-01 confirmed
- [x] apt update && apt upgrade completed
- [x] QEMU Guest Agent installed and running
- [x] ISO detached

---

## Step 3D — Harden All Three Baselines

Applied identical hardening to SOC-01, IR-01, and DOC-01:

| Control | Command | Verified |
|---------|---------|----------|
| NTP active | `timedatectl` → synchronized: yes, NTP: active | ✅ All three |
| UFW enabled | `sudo ufw allow 22/tcp` → `sudo ufw enable` | ✅ All three |
| Root SSH disabled | `PermitRootLogin no` in sshd_config | ✅ All three |
| SSH restarted | `sudo systemctl restart ssh` (not sshd — Ubuntu 24.04 renamed it) | ✅ All three |

### Issue: Ubuntu 24.04 SSH Service Name
`systemctl restart sshd` failed with "Unit sshd.service not found." Ubuntu 24.04 renamed the service from `sshd` to `ssh`. Used `systemctl restart ssh` instead.

---

## Step 3E — Install Wazuh on SOC-01

### Pre-Install
- Snapshot taken: `pre-wazuh-install` (no RAM, disk only)
- Thin pool at 2.16% before install

### Installation

| Detail | Value |
|--------|-------|
| Method | Wazuh Installation Assistant (wazuh-install.sh) |
| Version | Wazuh 4.11 |
| Deployment | All-in-one (Indexer + Manager + Dashboard) |
| Config | All components pointed to 192.168.58.60 |

### Components Installed

| Component | Purpose |
|-----------|---------|
| Wazuh Indexer (OpenSearch) | Indexes and stores all logs |
| Wazuh Manager | Receives events, decodes, matches rules, generates alerts |
| Wazuh Dashboard | Web UI for search, alerts, agent management |

### UFW Rules Added

| Port | Rule | Purpose |
|------|------|---------|
| 443/tcp | ALLOW | Wazuh Dashboard (HTTPS) |
| 1514/tcp | ALLOW | Wazuh Agent Communication |
| 1515/tcp | ALLOW | Wazuh Agent Enrollment |

### Verification
- [x] Dashboard accessible at https://192.168.58.60
- [x] Admin credentials captured and saved
- [x] UFW shows all four ports (22, 443, 1514, 1515)
- [x] All three Wazuh components healthy

---

## Step 3F — Install Velociraptor on IR-01

### Pre-Install
- Snapshot taken: `pre-velociraptor-install` (no RAM, disk only)

### Installation

| Detail | Value |
|--------|-------|
| Version | Velociraptor 0.75.6 |
| Binary | Downloaded from GitHub Releases (Linux AMD64, 87 MB) |
| Verified | `file` → ELF 64-bit LSB executable, `./velociraptor version` → 0.75.6 |
| Config | Generated with `./velociraptor config generate -i` |
| Deployment | Self-signed SSL |
| Cert Expiry | 10 years |

### Config Wizard Settings

| Setting | Value |
|---------|-------|
| OS | Linux |
| Datastore | /opt/velociraptor (default) |
| Frontend DNS | 192.168.58.61 |
| Frontend port | 8000 |
| GUI port | 8889 |
| GUI bind address | 0.0.0.0 (changed from default 127.0.0.1) |
| Websocket | No |
| Admin user | admin |

### Issue: GUI Bind Address Defaulted to 127.0.0.1
Config wizard set GUI bind to 127.0.0.1 — same as v1 Issue #5. Caught during post-config `grep bind_address` check. Changed to 0.0.0.0 in server.config.yaml before starting the service.

### Issue: Admin Password Lost
Password set during config wizard was not saved. Fixed with `velociraptor user add admin --role administrator` to reset.

### Service Configuration

| Detail | Value |
|--------|-------|
| Service file | /etc/systemd/system/velociraptor.service |
| ExecStart | /opt/velociraptor/velociraptor --config /opt/velociraptor/server.config.yaml frontend -v |
| Restart | on-failure |
| Enabled | Yes (starts on boot) |

### Files Installed

| File | Location | Purpose |
|------|----------|---------|
| velociraptor | /opt/velociraptor/ | Server binary |
| server.config.yaml | /opt/velociraptor/ | Server configuration |
| client.config.yaml | /opt/velociraptor/ | Client config (deploy to endpoints later) |

### UFW Rules Added

| Port | Rule | Purpose |
|------|------|---------|
| 8889/tcp | ALLOW | Velociraptor GUI |
| 8000/tcp | ALLOW | Velociraptor Frontend (client comms) |

### Verification
- [x] `systemctl status velociraptor` → active (running)
- [x] Dashboard accessible at https://192.168.58.61:8889
- [x] Admin login working (after password reset)
- [x] UFW shows all three ports (22, 8889, 8000)

---

## Step 3G — Install BookStack on DOC-01

### Installation

| Detail | Value |
|--------|-------|
| Method | Docker Compose |
| BookStack image | lscr.io/linuxserver/bookstack:latest |
| Database image | mariadb:10.11 (official — not LinuxServer) |
| Data directory | /opt/bookstack |
| Port mapping | 6875:80 |

### Docker Compose Configuration

| Variable | Value | Notes |
|----------|-------|-------|
| APP_URL | http://192.168.58.62:6875 | External access URL |
| APP_KEY | base64:SEWWBr27... | Generated BEFORE first boot |
| DB_HOST | bookstack_db | Container name of MariaDB |
| DB_USERNAME | bookstack | Must be DB_USERNAME, not DB_USER |
| DB_PASSWORD | stored offline | Must be DB_PASSWORD, not DB_PASS |
| DB_DATABASE | bookstackapp | Database name |
| MYSQL_ROOT_PASSWORD | stored offline | MariaDB root |
| MYSQL_USER | bookstack | Must match DB_USERNAME |
| MYSQL_PASSWORD | stored offline | Must match DB_PASSWORD |
| MYSQL_DATABASE | bookstackapp | Must match DB_DATABASE |

### Critical Lesson: First Boot Is Sacred

BookStack (Laravel) initializes the database on first `docker-compose up`. If the first boot fails (wrong key, wrong DB credentials, wrong image), the volumes retain broken state. Subsequent restarts read the broken data. This required 6 attempts to resolve:

| Attempt | Failure | Root Cause |
|---------|---------|------------|
| 1 | APP_KEY missing | No key generated before composing |
| 2 | Access denied for database_username | Wrong variable names (DB_USER vs DB_USERNAME) |
| 3 | Access denied for bookstack | LinuxServer MariaDB failed to create user |
| 4 | 500 Internal Server Error | Stale data from failed boots in volumes |
| 5 | APP_KEY missing again | Placeholder key left in compose file |
| 6 | ✅ Success | All fixes applied, volumes wiped, clean first boot |

### Prevention (Applied on Successful Attempt)
1. Generated real APP_KEY with `docker run --entrypoint /bin/bash ... appkey` BEFORE composing
2. Used correct variable names (DB_USERNAME, DB_PASSWORD)
3. Used official `mariadb:10.11` image instead of LinuxServer variant
4. Wiped volumes (`rm -rf bookstack_data bookstack_db_data`) before each retry
5. Verified every value in docker-compose.yml before running `docker-compose up`

### UFW Rules Added

| Port | Rule | Purpose |
|------|------|---------|
| 6875/tcp | ALLOW | BookStack web UI |

### Note on Docker and UFW
Docker modifies iptables directly, bypassing UFW. Port 6875 is accessible regardless of UFW state. For production Docker hosts, additional iptables configuration or `--iptables=false` would be needed.

### Verification
- [x] `docker ps` → both containers Up
- [x] `docker logs bookstack` → all migrations DONE, no errors
- [x] Dashboard accessible at http://192.168.58.62:6875
- [x] Default credentials changed (admin@admin.com / password → custom)
- [x] Credentials saved to Lab-Secrets-OFFLINE.txt
- [x] UFW shows ports 22 and 6875

---

## Step 3H — Port Audit

All listening ports verified against UFW rules across all three servers. Every externally-needed port has a UFW rule. Every internal-only port is either localhost-bound or UFW-blocked. No unnecessary exposure.

Full port audit results documented in `inventory/lab-inventory.md` → Section 6.

### Cross-Server Summary

| Service | Host | Port | Listening | UFW | Reachable |
|---------|------|------|-----------|-----|-----------|
| SSH | All three | 22 | ✅ | ✅ | ✅ |
| Wazuh Dashboard | SOC-01 | 443 | ✅ | ✅ | ✅ |
| Wazuh Agent Events | SOC-01 | 1514 | ✅ | ✅ | ✅ |
| Wazuh Agent Enrollment | SOC-01 | 1515 | ✅ | ✅ | ✅ |
| Velociraptor GUI | IR-01 | 8889 | ✅ | ✅ | ✅ |
| Velociraptor Frontend | IR-01 | 8000 | ✅ | ✅ | ✅ |
| BookStack | DOC-01 | 6875 | ✅ | ✅ | ✅ |

---

## Issues Resolved in Phase 3

| # | Problem | Fix |
|---|---------|-----|
| 11 | Ubuntu subnet format error | Use 192.168.58.0/24 not 255.255.255.0/24 |
| 12 | QEMU Guest Agent scary output | Verify with systemctl status — active (running) |
| 13 | SSH host key warnings on all servers | ssh-keygen -R for each IP |
| 14 | SSH service name (sshd vs ssh) | Ubuntu 24.04 uses ssh, not sshd |
| 15 | Wrong Velociraptor download (repo URL) | Use GitHub Releases API for correct binary URL |
| 16 | Wrong Velociraptor download (.sig file) | Verify with file command before executing |
| 17 | Velociraptor GUI bound to 127.0.0.1 | Edit config, change to 0.0.0.0 |
| 18 | Velociraptor admin password lost | Reset with velociraptor user add command |
| 19 | BookStack APP_KEY missing (6 attempts) | Generate key first, correct variables, wipe volumes, verify before boot |

---

## Thin Pool Status (Post-Phase 3)

lvs output: data pve twi-aotz-- 140.87g 2.16%

All four infrastructure VMs on NVMe thin pool. 2.16% used. Healthy headroom.

---

## Phase 3 — Complete ✅

| Step | Task | Status |
|------|------|--------|
| 3A | Build SOC-01 | ✅ |
| 3B | Build IR-01 | ✅ |
| 3C | Build DOC-01 | ✅ |
| 3D | Harden all three baselines | ✅ |
| 3E | Install Wazuh on SOC-01 | ✅ |
| 3F | Install Velociraptor on IR-01 | ✅ |
| 3G | Install BookStack on DOC-01 | ✅ |
| 3H | Document all listening ports | ✅ |

All three SOC backend services are installed, hardened, verified, and accessible. Ready for Phase 4 — Active Directory on DC-01.
