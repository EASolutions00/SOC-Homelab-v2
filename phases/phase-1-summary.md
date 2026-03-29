# Phase 1 — Platform Rebuild

## Step 1: Fresh Proxmox Install

### Target Hardware
- Dell OptiPlex 3090
- CPU: i5-10500T (6C/12T — shows as 12 CPUs in Proxmox)
- RAM: 38.89 GiB usable (40 GB physical)
- NVMe: 256 GB (Proxmox OS + fast VM storage)
- HDD: 500 GB (bulk storage — not yet configured)

### Install Decisions
| Setting | Value | Rationale |
|---------|-------|-----------|
| Filesystem | ext4 | Lower overhead than ZFS for 40 GB RAM |
| maxroot | ~68 GiB | Root filesystem for Proxmox OS |
| swapsize | 8 GiB | Adequate swap for 40 GB system |
| Management IP | 192.168.58.29/24 | Matches v2 IP plan |
| Gateway | 192.168.58.1 | Home router |
| Hostname | pve-01.lab.local | Matches v2 naming standard |
| Boot Mode | EFI (UEFI) | Matches Dell OptiPlex firmware |
| Proxmox Version | 9.1.1 | Latest stable |
| Kernel | Linux 6.17.2-1-pve | Latest PVE kernel |

### Post-Install Verification
- [x] Web UI accessible at https://192.168.58.29:8006
- [x] SSH accessible from main PC (host key updated after fresh install)
- [x] NVMe recognized: /dev/nvme0n1 (256 GB)
- [x] HDD recognized: /dev/sda (500 GB) — not yet configured as storage
- [x] vmbr0 bridge: active, autostart, 192.168.58.29/24, gateway 192.168.58.1
- [x] Thin pool created and empty
- [x] Credentials saved in Lab-Secrets-OFFLINE.txt

### Storage Baseline (Post-Install)
| Storage | Type | Size | Usage |
|---------|------|------|-------|
| local | Directory | On root FS | ISOs, backups, templates |
| local-lvm | LVM-Thin | 151.26 GB | 0.00% (empty) |
| HDD (/dev/sda) | Not configured | 500 GB | Pending Step 2 |

### Issues Resolved
- SSH host key mismatch after fresh install — removed old key with ssh-keygen -R, reconnected successfully

### Note
- Enterprise repository warning present — will be addressed in a later step

## Step 2 — Configure the 500 GB HDD as Proxmox Storage

### Objective
Wipe the old v1 HDD, create a clean filesystem, mount it permanently, and register it as Proxmox storage — creating a two-disk storage architecture that prevents the thin pool exhaustion from v1.

### HDD Inspection (Before Wipe)

Old v1 partition found:
- Partition: `/dev/sda1` (465.8 GiB, ext4)
- Old UUID: `7e043ae4-82cc-4c57-9a87-12bcb84e0d94`
- Mounted read-only at `/mnt` for inspection

Contents found:
| Directory | Size | Contents |
|-----------|------|----------|
| dump | 4K | Empty |
| images | 4K | Empty |
| lost+found | 16K | Filesystem recovery (normal) |
| private | 4K | Empty |
| snippets | 4K | Empty |
| template/cache | 4K | Empty |
| template/iso | 13 GB | Old v1 ISOs |

ISO files found on old HDD:
| File | Size |
|------|------|
| OPNsense-26.1.2-dvd-amd64.iso | 2.1 GB |
| ubuntu-24.04.4-live-server-amd64.iso | 3.2 GB |
| virtio-win-0.1.285.iso | 754 MB |
| WIn11_Enterprise_en-us_26200.6584.250915-1905.25h2_ge_release_svc_refresh.iso | 6.7 GB |

**Decision:** All ISOs already exist on main PC in `D:\SOC-Homelab-v2\isos\`. Nothing unique on HDD. Safe to wipe.

### Wipe and Partition

1. Unmounted inspection mount: `umount /mnt`
2. Wiped all disk signatures: `wipefs -a /dev/sda`
   - Removed: GPT header, GPT backup, PMBR signature
3. Created new GPT partition table and partition via `fdisk /dev/sda`:
   - `g` — new GPT label (GUID: 99BCCBD0-813D-498D-A5A0-11C12AEDBD68)
   - `n` — new partition 1, full disk (465.8 GiB)
   - `Y` — removed old ext4 signature
   - `w` — wrote changes to disk

### Format

- Command: `mkfs.ext4 /dev/sda1`
- Block size: 4K
- Total blocks: 122,096,384
- Inodes: 30,531,584
- Journal: 262,144 blocks (~1 GB)
- **New UUID: `9d1cb552-b026-4ba4-a528-353571e4d6cf`**

### Mount

- Mount point created: `mkdir -p /mnt/pve/hdd-store`
- Mounted: `mount /dev/sda1 /mnt/pve/hdd-store`
- Verified: `df -h` showed 458 GB total, 435 GB available, 1% used

### fstab Entry (Permanent Mount)

- Backed up fstab: `cp /etc/fstab /etc/fstab.bak`
- Added line: UUID=9d1cb552-b026-4ba4-a528-353571e4d6cf /mnt/pve/hdd-store ext4 defaults 0 2
- **Tested before reboot:**
- `umount /mnt/pve/hdd-store` — unmounted successfully
- `df -h` — confirmed fallback to root filesystem
- `mount -a` — remounted from fstab alone
- `df -h` — confirmed `/dev/sda1` returned at `/mnt/pve/hdd-store`
- `systemctl daemon-reload` — synced systemd with new fstab

### Proxmox Storage Registration

- Command: `pvesm add dir hdd-store --path /mnt/pve/hdd-store --content images,iso,backup,snippets,vztmpl`
- Verified from CLI: `pvesm status` — hdd-store active, ~458 GB total, 0.00% used
- Verified from Web UI: Datacenter → Storage → hdd-store visible with correct type, content, and path

### Final Storage Architecture

| Storage | Type | Location | Total | Available | Purpose |
|---------|------|----------|-------|-----------|---------|
| local | Directory | NVMe | ~68 GB | ~60 GB | ISOs, templates, backups (fast) |
| local-lvm | LVM-Thin | NVMe | 151.26 GB | 151.26 GB | Always-on VM disks (FW-01, SOC-01, IR-01, DOC-01) |
| hdd-store | Directory | HDD | ~458 GB | ~435 GB | On-demand VM disks (DC-01, WS-01, WS-02, ATK-01), ISOs, backups |

### Issues Resolved

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | `parted: command not found` | `parted` not included in default Proxmox 9.1 install | Used `fdisk` instead — universally available on all Linux systems |
| 2 | `mount -a` systemd hint: "your fstab has been modified but systemd still uses the old version" | systemd caches mount units and doesn't auto-detect fstab changes | Ran `systemctl daemon-reload` to sync systemd with updated fstab |

### Verification Checklist

- [x] Old HDD inspected before wiping (13 GB ISOs, all duplicates of main PC copies)
- [x] Disk signatures wiped (`wipefs -a`)
- [x] New GPT partition table created (`fdisk`)
- [x] Fresh ext4 filesystem formatted (`mkfs.ext4`)
- [x] New UUID assigned: `9d1cb552-b026-4ba4-a528-353571e4d6cf`
- [x] Mount point created at `/mnt/pve/hdd-store`
- [x] fstab entry added and tested with `mount -a`
- [x] systemd synced with `systemctl daemon-reload`
- [x] Registered as Proxmox storage via `pvesm add`
- [x] Verified from CLI (`pvesm status`) — active, correct size
- [x] Verified from Web UI (Datacenter → Storage) — correct type, content, path

## Step 3 — Create vmbr1 (Lab LAN Bridge)

### Objective
Create the isolated Lab LAN bridge so VMs on 10.10.10.0/24 can communicate without direct access to the Home LAN.

### Bridge Configuration

| Setting | vmbr0 (Home LAN) | vmbr1 (Lab LAN) |
|---------|------------------|------------------|
| Type | Linux Bridge | Linux Bridge |
| Autostart | Yes | Yes |
| Physical NIC | nic0 | none (internal-only) |
| CIDR | 192.168.58.29/24 | none (Proxmox doesn't participate) |
| Gateway | 192.168.58.1 | none |
| Comment | — | Lab LAN - isolated 10.10.10.0/24 |

### Configuration in `/etc/network/interfaces`
auto vmbr1 iface vmbr1 inet manual bridge-ports none bridge-stp off bridge-fd 0 #Lab LAN - isolated 10.10.10.0/24

### Verification
- Web UI: Datacenter → Storage → vmbr1 visible with correct type and settings
- CLI: `cat /etc/network/interfaces` confirmed vmbr1 written to disk
- Active status: "No" — expected, no VMs connected yet; will become active when FW-01 starts

### Issues Resolved

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | First `cat /etc/network/interfaces` showed no vmbr1 | Configuration created in web UI but "Apply Configuration" not yet clicked | Clicked "Apply Configuration" banner in web UI, re-verified file |

### Key Design Decisions
- **No IP on vmbr1:** Proxmox creates the virtual switch but doesn't join the Lab LAN — the only path between vmbr0 and vmbr1 will be through OPNsense (FW-01)
- **No physical NIC:** vmbr1 is internal-only — Lab LAN traffic never touches the physical network directly
- **Autostart enabled:** Bridge starts on every boot without manual intervention

---

## Step 4 — Update Proxmox and Verify System Basics

### Objective
Configure free repositories, update all packages, and verify time sync, hostname, and system identity before creating any VMs.

### Repository Configuration

#### Before (Default Proxmox Install)
| Repository File | Status | Problem |
|----------------|--------|---------|
| `pve-enterprise.sources` | Active | Requires paid subscription — `apt update` would fail |
| `ceph.sources` | Active | Requires paid subscription — `apt update` would fail |
| `debian.sources` | Active | Fine — provides base Debian packages |

#### After (Configured for Free Use)
| Repository File | Status | Action Taken |
|----------------|--------|-------------|
| `pve-enterprise.sources` | Disabled | Added `Enabled: no` as first line |
| `pve-enterprise.sources.bak` | Backup | Created before modifying |
| `ceph.sources` | Disabled | Added `Enabled: no` as first line |
| `ceph.sources.bak` | Backup | Created before modifying |
| `debian.sources` | Active | No changes needed |
| `pve-no-subscription.sources` | **Active (new)** | Created — points to `download.proxmox.com` |

#### No-Subscription Repository Contents
Types: deb URIs: http://download.proxmox.com/debian/pve Suites: trixie Components: pve-no-subscription Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg

### Package Update
- `apt update` — no errors, no subscription warnings
- `apt dist-upgrade` — all packages updated, no reboot required

### System Verification

| Check | Result |
|-------|--------|
| NTP service | Active |
| Clock synchronized | Yes |
| Time zone | Asia/Manila (PST, +0800) |
| RTC in local TZ | No (stores UTC — correct) |
| Hostname | pve-01 |
| Operating System | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.17.2-1-pve |
| Hardware | Dell OptiPlex 3090 |
| Proxmox VE | 9.1.1 |
| pve-manager | 9.1.6 |
| pve-qemu-kvm | 10.1.2-7 |
| swtpm | 0.8.0+pve3 (software TPM for Windows 11) |

---

## Step 5 — Phase 1 Final Verification

### All Phase 1 Deliverables Confirmed

| Requirement | Status | Evidence |
|-------------|--------|----------|
| Fresh Proxmox install | ✅ | `pveversion -v` shows 9.1.0 clean |
| Time sync | ✅ | NTP active, clock synchronized |
| Hostname | ✅ | `pve-01` |
| Bridge mapping | ✅ | vmbr0 (Home LAN) + vmbr1 (Lab LAN) in `/etc/network/interfaces` |
| Storage visibility | ✅ | `local`, `local-lvm`, `hdd-store` all active in `pvesm status` |
| Guest agent support plan | ✅ | `qemu-server` 9.1.4 installed, agent will be installed per-VM |
| Backup target visibility | ✅ | `hdd-store` accepts `backup` content type |
| All packages updated | ✅ | `apt dist-upgrade` clean, no reboot required |
| VM ID convention defined | ✅ | 100-149 infra, 200-249 enterprise, 300-349 temporary |

### Final Storage Architecture

| Storage | Type | Location | Total | Available | Purpose |
|---------|------|----------|-------|-----------|---------|
| local | Directory | NVMe | ~68 GB | ~60 GB | ISOs, templates, backups (fast) |
| local-lvm | LVM-Thin | NVMe | 151.26 GB | 151.26 GB | Always-on VM disks (FW-01, SOC-01, IR-01, DOC-01) |
| hdd-store | Directory | HDD | ~458 GB | ~435 GB | On-demand VM disks (DC-01, WS-01, WS-02, ATK-01), ISOs, backups |

### Final Network Architecture

| Bridge | Role | Physical NIC | Proxmox IP | Persistent |
|--------|------|-------------|------------|------------|
| vmbr0 | Home LAN (192.168.58.0/24) | nic0 | 192.168.58.29/24 | ✅ |
| vmbr1 | Lab LAN (10.10.10.0/24) | none (internal) | none | ✅ |

### Git Commit History (Phase 1)

| Commit | Message |
|--------|---------|
| `0feebe0` | Phase 1 Step 1: Fresh Proxmox verified — storage, network, bridges, SSH confirmed |
| `27e67cd` | Phase 1 Step 2: HDD wiped, formatted ext4, mounted, fstab tested, registered as Proxmox storage |
| Current | Phase 1 Steps 3-5: vmbr1 created, repos configured, system updated, Phase 1 verified complete |

---

## Phase 1 — Complete ✅

The hypervisor platform is clean, updated, and verified. Two-disk storage architecture prevents v1 thin pool exhaustion. Two-bridge network design provides segmentation foundation. All configuration is persistent across reboots. Ready for Phase 2 — Build the network perimeter (FW-01).



