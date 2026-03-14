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
