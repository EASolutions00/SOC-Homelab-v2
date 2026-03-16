# Phase 2 — OPNsense Firewall and Network Perimeter

## Objective

Build FW-01 as the only path between the Home LAN (192.168.58.0/24) and the Lab LAN (10.10.10.0/24). Every packet between the two networks must pass through OPNsense.

## Pre-Build: ISO Preparation

- OPNsense ISO was distributed as `.bz2` compressed archive
- Decompressed with 7-Zip on main PC: 527 MB → 2.1 GB ISO
- Uploaded to Proxmox local storage via web UI

## Step 1: FW-01 VM Creation

| Setting | Value |
|---------|-------|
| VM ID | 100 |
| Name | FW-01 |
| OS | OPNsense (Type: Other) |
| BIOS | SeaBIOS |
| CPU | 1 socket, 2 cores |
| RAM | 2048 MiB |
| Disk | 32 GiB on local-lvm (NVMe), VirtIO Block, Discard on |
| net0 | vmbr0 (WAN / Home LAN), VirtIO |
| net1 | vmbr1 (LAN / Lab LAN), VirtIO |
| QEMU Agent | Enabled |
| Proxmox Firewall | Disabled on both NICs |

### Issue: net1 on Wrong Bridge
Both NICs were initially assigned to vmbr0. Caught during hardware verification. Fixed by editing net1 to vmbr1 before first boot.

## Step 2: OPNsense Installation

| Setting | Value |
|---------|-------|
| Installer login | installer / opnsense |
| Filesystem | Auto (UFS) |
| Partition scheme | MBR (GPT failed with SeaBIOS — EFI mount error) |
| Disk | 32 GiB VirtIO |
| Root password | Saved to Lab-Secrets-OFFLINE.txt |

### Issue: GPT Partition Failed
GPT creates an EFI System Partition that SeaBIOS cannot use. Switched to MBR — works correctly with legacy BIOS.

### Post-Install
- ISO detached from VM hardware
- VM boots from installed disk (no "live mode from install media" message)

## Step 3: Interface Assignment

### Default (Wrong)
| Interface | OPNsense Role | Actual Bridge | Problem |
|-----------|---------------|---------------|---------|
| vtnet0 | LAN (192.168.1.1) | vmbr0 (Home LAN) | Should be WAN |
| vtnet1 | WAN (no IP) | vmbr1 (Lab LAN) | Should be LAN |

### After Swap (Correct)
| Interface | OPNsense Role | Bridge | IP |
|-----------|---------------|--------|-----|
| vtnet0 | WAN | vmbr0 | 192.168.58.123 (DHCP) |
| vtnet1 | LAN | vmbr1 | 10.10.10.1/24 (static) |

Fix: Console option 1 (Assign interfaces) → vtnet0 = WAN, vtnet1 = LAN

## Step 4: LAN Configuration

| Setting | Value |
|---------|-------|
| LAN IP | 10.10.10.1/24 |
| DHCP Server | Enabled |
| DHCP Range | 10.10.10.100 – 10.10.10.200 |
| HTTPS GUI | Enabled with self-signed certificate |

## Step 5: Connectivity Verification

| Test | Result |
|------|--------|
| ping 8.8.8.8 from FW-01 | ✅ All packets received |
| ping google.com from FW-01 | ✅ Resolved and replied |
| WAN DHCP lease | ✅ 192.168.58.123 from home router |
| LAN gateway | ✅ 10.10.10.1 responding |

## Step 6: Setup Wizard

| Setting | Value | Notes |
|---------|-------|-------|
| Hostname | FW-01 | Matches naming convention |
| Domain | localdomain | Lab — no real domain needed |
| Timezone | Asia/Manila | Matches Proxmox host for log correlation |
| Primary DNS | 8.8.8.8 | Google DNS |
| Secondary DNS | 8.8.4.4 | Google DNS backup |
| Override DNS | Enabled | Allows DHCP to override |
| Unbound Resolver | Enabled | Handles DNS for Lab LAN clients |
| DNSSEC Support | Enabled | Validates DNS responses |
| Harden DNSSEC | Disabled | Causes failures on unsigned domains |
| WAN Type | DHCP | IP from home router |
| Block RFC1918 | Disabled | WAN is on private network (192.168.58.0/24) |
| Block Bogons | Disabled | Same reason — private addressing on WAN |
| LAN IP | 10.10.10.1/24 | Verified — no change needed |
| DHCP on LAN | Enabled | Already configured |
| MultiWAN | Disabled | Single WAN connection |
| DHCP/DNS Registration | Enabled | Auto-registers DHCP clients in Unbound |
| IPsec | Disabled | No VPN needed |

## Step 7: WAN GUI Access

- OPNsense blocks WAN-side GUI access by default
- Firewall rule created (Pass TCP 192.168.58.0/24 → WAN:443) but OPNsense internal rules still block
- Listen Interfaces changed to All — still blocked after pfctl -e
- **Documented workaround:** Console → Shell → `pfctl -d` → use GUI → `pfctl -e` when done
- **Permanent fix:** Access from LAN-side VM after Phase 5

## Issues Resolved

| # | Problem | Fix |
|---|---------|-----|
| 6 | OPNsense ISO was bz2 compressed | Decompressed with 7-Zip |
| 7 | Both NICs on vmbr0 | Edited net1 to vmbr1 before first boot |
| 8 | GPT partition failed with SeaBIOS | Used MBR instead |
| 9 | Interface assignment backwards | Swapped via console option 1 |
| 10 | WAN GUI blocked after reload | pfctl -d workaround documented |

## Phase 2 Verification

| Requirement | Status |
|-------------|--------|
| FW-01 created with dual NICs | ✅ |
| WAN on vmbr0 with DHCP | ✅ 192.168.58.123 |
| LAN on vmbr1 with static IP | ✅ 10.10.10.1/24 |
| DHCP on LAN | ✅ 10.10.10.100–200 |
| NAT and internet connectivity | ✅ ping 8.8.8.8 |
| DNS resolution | ✅ ping google.com |
| Setup wizard completed | ✅ |
| GUI access documented | ✅ pfctl -d workaround |
| ISO detached | ✅ |
| Credentials saved | ✅ Lab-Secrets-OFFLINE.txt |

---

## Phase 2 — Complete ✅

The network perimeter is built. OPNsense provides NAT, routing, DHCP, and DNS between the Home LAN and Lab LAN. Ready for Phase 3 — Core SOC services.
