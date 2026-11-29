# Lab Inventory — SOC Homelab v2

## 1. Physical Hosts

### PVE-01 — Proxmox Hypervisor (Dedicated Lab Host)
- **Hardware:** Dell OptiPlex 3090
- **CPU:** i5-10500T (6C/12T)
- **RAM:** 40 GB (38.89 GiB usable)
- **Storage:**
- 256 GB NVMe — Proxmox OS + always-on VM storage (LVM thin pool)
- 512 GB SSD — bulk VM storage, ISOs, backups (replaced HDD during Phase 4)
- **Role:** Single hypervisor for all lab VMs
- **IP:** 192.168.58.29
- **Access:** https://192.168.58.29:8006
- **Proxmox Version:** 9.1.1 (pve-manager 9.1.6)
- **Kernel:** Linux 6.17.2-1-pve

### LAB-WS-01 — Analyst Workstation
- **Hardware:** Ryzen 9 7950X
- **RAM:** 64 GB
- **Role:** Management access (SSH, browser, RDP), documentation, screenshots, GitHub
- **Note:** No lab VMs run here. All VMs run on PVE-01.

## 2. Naming Standard

| Category | Pattern | Examples |
|----------|---------|----------|
| Infrastructure | FW-##, SOC-##, IR-##, DOC-## | FW-01, SOC-01, IR-01, DOC-01 |
| Enterprise | DC-##, WS-## | DC-01, WS-01, WS-02 |
| Attacker | ATK-## | ATK-01 |

**Why this naming?**
- Professional and interview-ready
- Matches real enterprise conventions
- No "VICTIM" naming — that implies attacker-centric thinking, not defender-centric

## 3. VM Inventory

### Infrastructure VMs (Home LAN — vmbr0)

| VM | ID | OS | IP | Storage | Disk | RAM | vCPU | Role | State |
|----|-----|----|----|---------|------|-----|------|------|-------|
| FW-01 | 100 | OPNsense | WAN: DHCP / LAN: 10.10.10.1 | NVMe | 32 GB | 2 GB | 2 | Firewall / Router | Always-on |
| SOC-01 | 110 | Ubuntu Server 24.04 | 192.168.58.60 | NVMe | 80 GB | 6 GB | 4 | Wazuh SIEM (v4.11.2) | Always-on |
| IR-01 | 120 | Ubuntu Server 24.04 | 192.168.58.61 | NVMe | 40 GB | 4 GB | 2 | Velociraptor DFIR | Always-on |
| DOC-01 | 130 | Ubuntu Server 24.04 | 192.168.58.62 | NVMe | 20 GB | 2 GB | 2 | BookStack docs | Always-on |

### Enterprise / Test VMs (Lab LAN — vmbr1)

| VM | ID | OS | IP | Storage | Disk | RAM | vCPU | Role | State |
|----|-----|----|----|---------|------|-----|------|------|-------|
| DC-01 | 200 | Windows Server 2025 | 10.10.10.5 | SSD | 60 GB | 4 GB | 2 | AD DS + DNS | On-demand |
| WS-01 | 210 | Windows 11 Enterprise | 10.10.10.10 | SSD | 60 GB | 8 GB | 8 | Domain workstation | On-demand |
| WS-02 | 211 | Windows 11 Enterprise | 10.10.10.11 | SSD | 60 GB | 4 GB | 2 | Domain workstation | On-demand |
| ATK-01 | 220 | Kali Linux | 10.10.10.99 | SSD | 60 GB | 2 GB | 2 | Attacker | On-demand |


### VM Configuration Notes

| VM | BIOS | Machine | TPM | CPU Type | Disk Cache | Discard | IO Thread |
|----|------|---------|-----|----------|------------|---------|-----------|
| FW-01 | SeaBIOS | i440fx | No | Default | Default | Yes | No |
| SOC-01 | SeaBIOS | i440fx | No | host | Write back | Yes | Yes |
| IR-01 | SeaBIOS | i440fx | No | host | Write back | Yes | Yes |
| DOC-01 | SeaBIOS | i440fx | No | host | Write back | Yes | Yes |
| DC-01 | SeaBIOS | i440fx | No | host | Write back | Yes | Yes |
| WS-01 | OVMF (UEFI) | q35 | v2.0 | host | Write back | Yes | Yes |
| WS-02 | OVMF (UEFI) | q35 | v2.0 | host | Write back | Yes | Yes |
| ATK-01 | SeaBIOS | i440fx | No | host | Write back | Yes | Yes |


### RAM Budget

| Component | RAM |
|-----------|-----|
| Proxmox OS overhead | ~2 GB |
| FW-01 | 2 GB |
| SOC-01 | 6 GB |
| IR-01 | 4 GB |
| DOC-01 | 2 GB |
| DC-01 | 4 GB |
| WS-01 | 8 GB |
| WS-02 | 4 GB |
| ATK-01 | 2 GB |
| **Total (all on)** | **~34 GB** |
| **Available** | **40 GB** |
| **Headroom** | **~6 GB** |

**Note:** ATK-01 and workstations are on-demand. Typical running total is ~20 GB (infra only) to ~34 GB (full lab).


## 4. VM ID Convention

| Range | Category |
|-------|----------|
| 100–149 | Infrastructure |
| 200–249 | Enterprise / workstations / test |
| 300–349 | Temporary / one-off testing |

## 5. Storage Rules

### NVMe Thin Pool (local-lvm — 140.87 GiB total)
**Allowed:** FW-01, SOC-01, IR-01, DOC-01

**Current usage (post-Phase 4):**
| VM | Disk Size | Notes |
|----|-----------|-------|
| FW-01 | 32 GiB | OPNsense + future plugins |
| SOC-01 | 80 GiB | Wazuh indexer — heaviest I/O |
| IR-01 | 40 GiB | Velociraptor — migrated from hdd-store during Phase 4 |
| DOC-01 | 20 GiB | BookStack — lightweight |
| **Total provisioned** | **172 GiB** | Thin-provisioned; actual usage ~48 GiB (34.25%) |

**Why these VMs on NVMe?** SOC-01 does heavy disk I/O for log indexing. FW-01 must be responsive. IR-01 and DOC-01 were placed on NVMe because thin pool had ample room. IR-01 was originally on hdd-store and migrated to NVMe during the Phase 4 disk swap to free the old HDD for replacement.

### SSD Store (hdd-store — ~469 GB, backed by SATA SSD since Phase 4)
**Allowed:** All on-demand VMs (DC-01, WS-01, WS-02, ATK-01), ISO images, backups, exports

**Note:** The Proxmox storage name remains `hdd-store` for consistency with existing configuration. The backing hardware was replaced from a spinning HDD to a SATA SSD during Phase 4.

**Current usage (post-Phase 5):**
| VM | Disk Size | Notes |
|----|-----------|-------|
| DC-01 | 60 GiB | AD DS + DNS |
| WS-01 | 60 GiB | Domain workstation — domain joined to corp.lab |
| WS-02 | 60 GiB | Domain workstation — domain joined to corp.lab |
| **Total provisioned** | **180 GiB** | ATK-01 will be added in later phases |

### Installed Agents and Tools

| Software | Version | Installed On | Config |
|----------|---------|-------------|--------|
| Sysmon64 | Latest | DC-01, WS-01, WS-02 | SwiftOnSecurity sysmonconfig-export.xml |
| Wazuh Agent | 4.11.2 | DC-01, WS-01, WS-02 | Custom ossec.conf — added Sysmon + PowerShell event channels (Phase 6) |
| Velociraptor Client | Latest | DC-01, WS-01, WS-02 | Default client config pointing to IR-01 (192.168.58.61:8000) |
| QEMU Guest Agent | Latest | All VMs | Default |
| VirtIO Drivers | 0.1.285 | All Windows VMs | Default |

### Group Policy Objects

| GPO Name | Linked To | What It Does |
|----------|-----------|-------------|
| Default Domain Policy | corp.lab (domain root) | Default password and account policies |
| Default Domain Controllers Policy | OU=Domain Controllers | Default DC settings + PowerShell Script Block Logging (added Phase 6) |
| Workstation-Logging-Policy | OU=Workstations,OU=Corp | Audit policies, PowerShell Script Block Logging, Module Logging, command line in process creation |

**Note:** ICMPv4 inbound allow rule on WS-01 and WS-02 is a local-only setting (PersistentStore), not managed by GPO. Applied during Phase 6 connectivity incident.

### Custom Wazuh Detection Rules (local_rules.xml on SOC-01)

| Rule ID | Level | Description | MITRE | Added |
|---------|-------|-------------|-------|-------|
| 100010 | 6 (Informational) | PowerShell Script Block Logging — script block captured (Event 4104) | T1059.001 | Phase 6 |
| 100020 | 10 (High) | Brute force: built-in rule 60122 (failed logon, Event 4625) fires 5+ times within 120 seconds | T1110.001 | Phase 7 (Scenario 01) |
| 100021 | 10 (High) | Account lockout (Event 4740): escalates built-in rule 60115 (level 9) | Not recorded | Phase 7 (Scenario 01) |

**Note:** Rules 100020 and 100021 are taken from the Scenario 01 report (`detection-lab/scenarios/01-brute-force-logon/`); their XML is not in this repo. T1110.001 is the technique that report maps the attack to. It names no technique for 100021.

**Planned rules (Phase 7 — Detection Engineering):**

| Rule ID | Level | Trigger Keywords | Purpose |
|---------|-------|-----------------|---------|
| 100011 | 10 | Invoke-WebRequest, DownloadString, Net.WebClient | Download cradles |
| 100012 | 10 | -EncodedCommand, FromBase64String, GZipStream | Obfuscation |
| 100013 | 12 | Invoke-Mimikatz, sekurlsa, lsadump | Credential access |
| 100014 | 14 | Invoke-Shellcode, amsiInitFailed, Disable-Amsi | AMSI bypass / exploitation |


## 6. Services and Verified Ports

### Access URLs

| Service | Host | URL | Port |
|---------|------|-----|------|
| Wazuh Dashboard | SOC-01 | https://192.168.58.60 | 443/tcp |
| Velociraptor GUI | IR-01 | https://192.168.58.61:8889 | 8889/tcp |
| BookStack | DOC-01 | http://192.168.58.62:6875 | 6875/tcp |
| OPNsense GUI | FW-01 | https://10.10.10.1 (LAN side only) | 443/tcp |
| Proxmox GUI | PVE-01 | https://192.168.58.29:8006 | 8006/tcp |

### Agent / Client Ports

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| Wazuh Agent Events | SOC-01 | 1514/tcp | Agents send log data here |
| Wazuh Agent Enrollment | SOC-01 | 1515/tcp | New agents register here |
| Wazuh Syslog Receiver | SOC-01 | 514/udp | OPNsense firewall log reception (added Phase 6) |
| Velociraptor Frontend | IR-01 | 8000/tcp | Clients check in and receive tasks |

### Port Audit (Verified Phase 3 Step 3H — updated Phase 6)

**SOC-01 (192.168.58.60)**

| Port | Process | Bound To | UFW | Status |
|------|---------|----------|-----|--------|
| 22/tcp | sshd | 0.0.0.0 | ALLOW | ✅ Reachable |
| 443/tcp | node (Dashboard) | 0.0.0.0 | ALLOW | ✅ Reachable |
| 514/udp | wazuh-remoted (syslog) | 0.0.0.0 | ALLOW | ✅ Reachable — OPNsense log reception (added Phase 6) |
| 1514/tcp | wazuh-remoted | 0.0.0.0 | ALLOW | ✅ Reachable |
| 1515/tcp | wazuh-authd | 0.0.0.0 | ALLOW | ✅ Reachable |
| 55000/tcp | python3 (Wazuh API) | 0.0.0.0 | No rule | ✅ Blocked by UFW — correct for all-in-one |
| 9200/tcp | java (OpenSearch) | 127.0.0.1 | No rule | ✅ Localhost only — correct |
| 9300/tcp | java (OpenSearch) | 127.0.0.1 | No rule | ✅ Localhost only — correct |

**IR-01 (192.168.58.61)**

| Port | Process | Bound To | UFW | Status |
|------|---------|----------|-----|--------|
| 22/tcp | sshd | 0.0.0.0 | ALLOW | ✅ Reachable |
| 8889/tcp | velociraptor (GUI) | 0.0.0.0 | ALLOW | ✅ Reachable |
| 8000/tcp | velociraptor (Frontend) | 0.0.0.0 | ALLOW | ✅ Reachable |
| 8001/tcp | velociraptor (monitoring) | 127.0.0.1 | No rule | ✅ Localhost only — correct |
| 8003/tcp | velociraptor (API) | 127.0.0.1 | No rule | ✅ Localhost only — correct |

**DOC-01 (192.168.58.62)**

| Port | Process | Bound To | UFW | Status |
|------|---------|----------|-----|--------|
| 22/tcp | sshd | 0.0.0.0 | ALLOW | ✅ Reachable |
| 6875/tcp | docker-proxy (BookStack) | 0.0.0.0 | ALLOW | ✅ Reachable |
| 33399/tcp | containerd | 127.0.0.1 | No rule | ✅ Localhost only — correct |

**Note:** Docker modifies iptables directly and can bypass UFW. Port 6875 is accessible regardless of UFW state. For production Docker hosts, additional iptables rules or `--iptables=false` would be needed.

## 7. Hardening Baseline (Applied to SOC-01, IR-01, DOC-01)

| Control | Setting | Verified |
|---------|---------|----------|
| NTP | Active, clock synchronized | ✅ All three |
| UFW | Enabled, only required ports allowed | ✅ All three |
| Root SSH | PermitRootLogin no | ✅ All three |
| QEMU Guest Agent | Installed and running | ✅ All three |
| OS Updates | apt update && apt upgrade applied | ✅ All three |
