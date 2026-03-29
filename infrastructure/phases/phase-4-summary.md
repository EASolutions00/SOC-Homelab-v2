# Phase 4 - Active Directory on DC-01

## What This Phase Was Supposed to Be

Build the lab's first Windows server, promote it to a domain controller for corp.lab, seed the directory with OUs, users, and groups, and finally close the identity gap that was never finished in v1.

## What This Phase Actually Became

All of the above, plus a full storage hardware swap. Before DC-01 could be built properly, the old HDD had to be audited, a live VM disk had to be rescued, and the spinning disk had to be replaced with a SATA SSD. It was more work than planned, but it fixed two problems at the same time instead of one.

---

## Pre-Phase 4 - ISO Check and Management Constraint

DC-01 lives on the Lab LAN (vmbr1), which is not directly reachable from the Home LAN. All Phase 4 work on DC-01 was done through the Proxmox console.

Management constraint:
- Home LAN: 192.168.58.0/24
- Lab LAN: 10.10.10.0/24
- Direct route from Home LAN to Lab LAN: none
- DC-01 management method: Proxmox console only

ISOs available on Proxmox:
- Windows_Server_2025_26100.32230.260111-0550_x64FRE_en-us.iso (used for DC-01)
- virtio-win-0.1.285.iso (used for VirtIO drivers during install)

The original plan mentioned Windows Server 2022, but the available ISO was Server 2025 Evaluation. AD DS and DNS behavior is the same for what this lab needs, so that was fine.

---

## Step 4A - Audit hdd-store Before the Disk Swap

Before doing anything with the old HDD, the first job was checking what was actually stored on it.

Contents found on the old HDD:
- hdd-store:120/vm-120-disk-0.qcow2 - IR-01 live system disk (40 GiB)
- hdd-store:200/vm-200-disk-0.qcow2 - incomplete DC-01 disk (60 GiB)
- ubuntu-24.04.4-live-server-amd64.iso - safe to re-upload
- virtio-win-0.1.285.iso - safe to re-upload
- Windows_Server_2025 ISO - safe to re-upload

### Critical Finding

IR-01's live disk was sitting on hdd-store.

This was the single biggest catch in the whole phase. DC-01 was disposable since the install was stopped midway. But IR-01 had a fully working Velociraptor 0.75.6 installation with the server config, client config, systemd service, admin user, and the GUI bind fix from Phase 3 Issue #17. If the HDD had been pulled without checking, IR-01 would have been dead and Velociraptor would have needed a complete rebuild.

The ISOs were all re-uploadable from the main PC, so those were not a concern.

---

## Step 4B - Migrate IR-01 Off the HDD

To make the physical disk swap safe, IR-01 had to move from hdd-store to local-lvm on the NVMe thin pool before anything else happened.

Migration details:
- VM: IR-01
- VM ID: 120
- Source: hdd-store:120/vm-120-disk-0.qcow2
- Destination: local-lvm
- Disk device: virtio0

### Issue #20 - Snapshot Blocked the Disk Move

The first qm move-disk attempt failed:

    you can't move a disk with snapshots and delete the source

IR-01 still had the pre-velociraptor-install snapshot from Phase 3. Velociraptor installed successfully, the service was confirmed running, and the GUI was verified working. The snapshot had served its purpose but was never cleaned up afterward.

This was actually the snapshot policy working as designed: create before risky work, delete after validation. It just had not been deleted yet.

### Fix Applied

1. Listed snapshots on VM 120
2. Deleted pre-velociraptor-install
3. Re-ran the disk move with --delete 1
4. Confirmed virtio0 now pointed to local-lvm

### Post-Migration Verification

- [x] IR-01 started successfully after the move
- [x] SSH access to 192.168.58.61 still worked
- [x] systemctl status velociraptor showed active (running)
- [x] Velociraptor GUI loaded at https://192.168.58.61:8889
- [x] Frontend ready on https://192.168.58.61:8000

### Issue #21 - lvs Run on the Wrong Machine

After the migration, the thin pool check was accidentally run inside the IR-01 guest instead of on the Proxmox host. LVM commands need to run on the hypervisor, not inside a VM. The check was re-run on pve-01.

### Thin Pool After Migration

- Before IR-01 migration: 2.16%
- After IR-01 migration: 34.13%

The jump was bigger than expected. When Proxmox converts qcow2 to LVM-thin, it copies all allocated clusters including blocks from deleted files, package caches, and untrimmed writes. That is normal for a qcow2-to-LVM conversion.

34.13% is healthy. The v1 crisis started at 83%. Over 90 GiB of actual free space remained.

---

## Step 4C - Remove the Old HDD From Proxmox

Once IR-01 was safe on NVMe, the old hdd-store was detached cleanly.

Cleanup completed:
- Destroyed incomplete DC-01 VM 200
- Removed hdd-store from Proxmox with pvesm remove
- Unmounted /mnt/pve/hdd-store
- Removed old HDD UUID from /etc/fstab
- Ran systemctl daemon-reload

Verification before physical shutdown:
- [x] pvesm status showed only local and local-lvm
- [x] df -h | grep hdd returned nothing
- [x] grep hdd /etc/fstab returned nothing
- [x] qm list showed only VMs 100, 110, 120, 130
- [x] All four always-on infrastructure VMs still running

VMs were shut down in reverse dependency order (DOC-01, IR-01, SOC-01, FW-01), then Proxmox was powered off for the physical swap.

---

## Step 4D - Replace the Old HDD With a SATA SSD

The old 500 GB spinning disk was removed from the Dell OptiPlex 3090 SATA bay and replaced with a 2.5 inch SATA SSD.

New SSD details:
- Detected device: /dev/sda
- Reported size: 476.9 GiB
- Previous content: had an old NTFS signature from a previous life, wiped with wipefs
- Partitioned with fdisk (GPT, single partition)
- Formatted with ext4
- New UUID: 4047f78c-b51a-4a78-b4ff-b9e24d661d34

### Issue #23 - fstab UUID Almost Written With Quotes

blkid outputs the UUID in quotes, but /etc/fstab should not use quoted values.

Wrong format (nearly written):

    UUID="4047f78c-b51a-4a78-b4ff-b9e24d661d34" /mnt/pve/hdd-store ext4 defaults 0 2

Correct format (what was actually written):

    UUID=4047f78c-b51a-4a78-b4ff-b9e24d661d34 /mnt/pve/hdd-store ext4 defaults 0 2

The bad entry was caught and replaced with the correct one before it could cause a mount failure on reboot.

### Re-Register hdd-store

After mounting and verifying the fstab entry, hdd-store was added back into Proxmox.

Configuration used:
- Storage name: hdd-store
- Type: Directory
- Path: /mnt/pve/hdd-store
- Allowed content: images,iso,backup,snippets,vztmpl

The storage name stayed the same for consistency with all existing documentation. The only thing that changed was the backing hardware: SSD instead of spinning disk.

### Post-Swap Verification

- [x] hdd-store showed as active in Proxmox
- [x] Total capacity displayed at about 469 GB
- [x] Available space showed about 445 GB
- [x] Mount persisted correctly through /etc/fstab
- [x] pvesm status showed local, local-lvm, and hdd-store all active

---

## Step 4E - Bring Core Services Back Online

Once the new SSD was ready, the always-on infrastructure VMs were started again and checked one by one.

Services verified:
- [x] Wazuh Dashboard at https://192.168.58.60 - login successful
- [x] Velociraptor GUI at https://192.168.58.61:8889 - login successful
- [x] BookStack at http://192.168.58.62:6875 - login successful

### Issue #24 - Wazuh Password Not Immediately Available

During validation, the Wazuh admin password had to be recovered.

Recovery method:
- Extracted wazuh-passwords.txt from ~/wazuh-install-files.tar on SOC-01
- Password recovered successfully
- Credentials saved back to Lab-Secrets-OFFLINE.txt

---

## Step 4F - Upload ISOs and Recreate DC-01

Windows Server 2025 and VirtIO ISOs were re-uploaded to hdd-store from the main PC. Then DC-01 was rebuilt from scratch.

### VM Specifications

- VM ID: 200
- Name: DC-01
- OS: Windows Server 2025 Standard (Desktop Experience) Evaluation
- BIOS: SeaBIOS
- Machine type: i440fx
- SCSI controller: VirtIO SCSI single
- CPU: 2 cores, host type
- RAM: 4096 MiB
- Disk: 60 GiB on hdd-store, VirtIO Block, Write back cache, Discard on, IO Thread on
- Network: vmbr1 (Lab LAN), VirtIO, Proxmox firewall enabled
- QEMU Guest Agent: enabled

### Attached ISOs

- IDE2: Windows_Server_2025_26100.32230.260111-0550_x64FRE_en-us.iso
- IDE0: virtio-win-0.1.285.iso

### Pre-Boot Hardware Checks

- [x] virtio0 disk attached on hdd-store
- [x] Windows Server ISO attached
- [x] VirtIO ISO attached
- [x] net0 confirmed on vmbr1
- [x] Not accidentally attached to vmbr0
- [x] 4 GB RAM and 2 vCPU assigned

---

## Step 4G - Install Windows Server 2025

Windows Server 2025 was installed using the Desktop Experience edition.

Install choices:
- Product key: skipped (evaluation)
- Edition: Windows Server 2025 Standard (Desktop Experience)
- Install type: Custom
- Local admin account: Administrator

### Issue #22 - Windows Setup Could Not See the Disk

When the installer reached the disk selection screen, no drives were visible. This is expected with VirtIO disks on Proxmox.

Fix applied:
- Clicked Load driver in the installer
- Browsed to the VirtIO ISO
- Path used: vioscsi > 2k25 > amd64
- Selected the Red Hat VirtIO SCSI controller driver
- After loading, the 60 GB disk appeared
- Installation continued normally

Post-install:
- [x] Administrator password set and saved to Lab-Secrets-OFFLINE.txt

The install was noticeably faster on SSD compared to what the old HDD would have been.

---

## Step 4H - Initial Windows Configuration

After installation, base configuration was done through the Proxmox console.

Tasks completed:
- Renamed server to DC-01 (triggered reboot)
- Verified network adapter was working (Red Hat VirtIO driver loaded automatically)
- Set static IP to 10.10.10.5/24
- Set default gateway to 10.10.10.1
- Set temporary DNS to 10.10.10.1 (OPNsense)
- Verified gateway connectivity (ping 10.10.10.1)
- Verified internet access (ping 8.8.8.8)
- Verified DNS resolution (ping google.com)
- Installed VirtIO guest tools and QEMU Guest Agent
- Verified QEMU-GA service was running
- Detached both ISOs from hardware tab

### Base Configuration Verification

- [x] Hostname: DC-01
- [x] IP: 10.10.10.5/24
- [x] Gateway: 10.10.10.1
- [x] DNS (temporary): 10.10.10.1
- [x] Internet access: working
- [x] DNS resolution: working
- [x] QEMU Guest Agent: running

---

## Step 4I - Promote DC-01 to Domain Controller

This was the main goal of Phase 4: create the first AD forest and make DC-01 authoritative for corp.lab.

### Roles Installed

- Active Directory Domain Services - Success: True
- DNS Server - Success: True

### Promotion Settings

- Domain name: corp.lab
- NetBIOS name: CORP
- Forest mode: WinThreshold
- Domain mode: WinThreshold
- DNS installed during promotion: yes
- DSRM password: set and saved to Lab-Secrets-OFFLINE.txt

Server rebooted automatically after promotion. Login changed to CORP\Administrator.

### Post-Promotion DNS Configuration

After logging back in, DNS was updated so DC-01 points to itself first:
- Preferred DNS: 127.0.0.1 (itself, authoritative for corp.lab)
- Secondary DNS: 10.10.10.1 (OPNsense, fallback for internet resolution)
- DNS forwarder: 10.10.10.1

### Verification Output

Domain controller check:

    Name  IPv4Address IsGlobalCatalog
    ----  ----------- ---------------
    DC-01 10.10.10.5             True

Domain check:

    DNSRoot         DomainMode InfrastructureMaster
    -------         ---------- --------------------
    corp.lab Windows2016Domain DC-01.corp.lab

DNS zone check:

    ZoneName ZoneType IsDsIntegrated
    -------- -------- --------------
    corp.lab Primary            True

Internal DNS test:

    nslookup corp.lab 127.0.0.1
    Name:    corp.lab
    Address:  10.10.10.5

External DNS test:

    nslookup google.com 127.0.0.1
    Name:    google.com
    Addresses:  142.251.220.174

Internet connectivity test:

    Test-Connection google.com -Count 2
    DC-01 -> google.com  142.251.220.174  32 bytes  3ms

### Verification Summary

- [x] Get-ADDomainController showed DC-01, 10.10.10.5, Global Catalog True
- [x] Get-ADDomain showed corp.lab, Windows2016Domain
- [x] DNS zone corp.lab is Primary and AD-integrated
- [x] nslookup corp.lab 127.0.0.1 returned 10.10.10.5
- [x] nslookup google.com 127.0.0.1 resolved through forwarder
- [x] Test-Connection google.com succeeded at 3ms

### Note on Domain Functional Level

The domain mode displayed as Windows2016Domain, which is expected. WinThreshold is the internal name and Windows2016Domain is the label Microsoft still uses for the highest current AD functional level, even on Server 2022 and 2025.

At this point, corp.lab was live and DC-01 was functioning as the first domain controller and DNS server on the Lab LAN.

---

## Step 4J - AD Seeding Work (Verified)

The AD seeding commands for OUs, users, and groups were executed during the working session. Verification output was captured in a follow-up session and confirmed all objects created correctly.

### Verification Output

OUs (7 total):

    Name               DistinguishedName
    ----               -----------------
    Domain Controllers OU=Domain Controllers,DC=corp,DC=lab
    Corp               OU=Corp,DC=corp,DC=lab
    Workstations       OU=Workstations,OU=Corp,DC=corp,DC=lab
    Users              OU=Users,OU=Corp,DC=corp,DC=lab
    Admins             OU=Admins,OU=Corp,DC=corp,DC=lab
    Service Accounts   OU=Service Accounts,OU=Corp,DC=corp,DC=lab
    Groups             OU=Groups,OU=Corp,DC=corp,DC=lab

Users (5 total):

    Name           SamAccountName Enabled Description
    ----           -------------- ------- -----------
    Helpdesk Admin helpdesk.admin    True IT Helpdesk - local admin on workstations
    SVC Backup     svc.backup        True Service account - backup operations
    Disabled Test  disabled.test    False Disabled test account - do not enable without authorization
    Alice User     alice.user        True Standard domain user
    Bob User       bob.user          True Standard domain user

Groups (2 total):

    Name                    GroupScope
    ----                    ----------
    IT-Admins                   Global
    Workstation-LocalAdmins     Global

Group Membership:

    IT-Admins members:              helpdesk.admin
    Workstation-LocalAdmins members: helpdesk.admin


### Prepared OU Structure (under OU=Corp,DC=corp,DC=lab)

- Corp (top-level, protected from accidental deletion)
- Workstations
- Users
- Admins
- Service Accounts
- Groups

### Prepared User Accounts

- alice.user - standard domain user (OU=Users)
- bob.user - standard domain user (OU=Users)
- helpdesk.admin - IT helpdesk with local admin on workstations (OU=Admins)
- svc.backup - service account for backup operations (OU=Service Accounts)
- disabled.test - disabled test account, should never log in (OU=Users, disabled)

### Prepared Security Groups (OU=Groups)

- IT-Admins - IT administrators with elevated access
- Workstation-LocalAdmins - local admin rights on domain workstations

### Prepared Group Membership

- helpdesk.admin added to IT-Admins
- helpdesk.admin added to Workstation-LocalAdmins

### Prepared Behavioral Baseline

This table was defined for detection work in later phases:

- alice.user: standard user, logs into WS-01/WS-02. Suspicious if logging into DC-01, running PowerShell, or added to admin groups.
- bob.user: standard user, same as alice. Suspicious if same.
- helpdesk.admin: privileged, logs into workstations for support. Suspicious if logging in at odd hours, creating admin accounts, or disabling security tools.
- svc.backup: service account, runs scheduled tasks only. Suspicious if interactive logon, running PowerShell, or creating files outside backup paths.
- disabled.test: disabled, should never log in. Any logon attempt is suspicious.
- CORP\Administrator: domain admin, DC-01 management only. Suspicious if used on workstations or for daily work.

All credentials were saved to Lab-Secrets-OFFLINE.txt. OUs, users, groups, and group memberships were created and verified with captured output in the follow-up session.

---

## Issues Resolved in Phase 4

Issue #20 - IR-01 disk on HDD, snapshot blocked migration
- Caught during the pre-swap audit; IR-01 live disk was on hdd-store
- pre-velociraptor-install snapshot blocked qm move-disk
- Deleted the snapshot, then migrated IR-01 to local-lvm successfully
- Velociraptor survived the move without any reconfiguration

Issue #21 - Thin pool check run inside guest instead of on Proxmox
- lvs was accidentally run on IR-01 as iradmin
- LVM commands only work on the hypervisor, not inside VMs
- Re-ran on pve-01 to get the correct thin pool data

Issue #22 - Windows setup showed no drives during DC-01 install
- Standard VirtIO behavior on Proxmox
- Loaded Red Hat VirtIO SCSI driver from virtio-win-0.1.285.iso
- Path: vioscsi > 2k25 > amd64
- 60 GB disk appeared after driver loaded

Issue #23 - New SSD fstab entry almost written with quoted UUID
- blkid outputs UUID in quotes, fstab expects no quotes
- Caught and corrected before it could cause a mount failure

Issue #24 - Wazuh dashboard credentials not available after restart cycle
- Recovered password from wazuh-install-files.tar on SOC-01
- Saved credentials back to Lab-Secrets-OFFLINE.txt


---

## Storage Status After Phase 4

Final storage layout:

local:
- Type: Directory
- Backing: NVMe
- Total: about 68 GB
- Used: about 7 GB
- Status: Active

local-lvm:
- Type: LVM-thin
- Backing: NVMe
- Total: 140.87 GB
- Data used: 34.25%
- Status: Active

hdd-store:
- Type: Directory
- Backing: SATA SSD (new)
- Total: about 469 GB
- Used: about 2 MB (just formatted)
- Status: Active

VMs on NVMe (local-lvm):
- FW-01: 32 GiB
- SOC-01: 80 GiB
- IR-01: 40 GiB (migrated this phase)
- DOC-01: 20 GiB
- Total provisioned: 172 GiB on 140.87 GiB pool
- Overcommitted but actual usage only 34.25%, thin provisioning handles it fine

VMs on SSD (hdd-store):
- DC-01: 60 GiB

This matches the storage policy: NVMe thin pool for always-on infrastructure, SSD for on-demand VMs. No repeat of the v1 thin pool crisis.

---

## Phase 4 Status

- [x] Confirm ISOs and management path
- [x] Audit old HDD contents
- [x] Migrate IR-01 from HDD to NVMe
- [x] Delete stale snapshot blocking the migration
- [x] Remove old HDD from Proxmox cleanly
- [x] Shut down and physically swap HDD for SATA SSD
- [x] Format, mount, and register new SSD as hdd-store
- [x] Bring all core services back online and verify
- [x] Recover Wazuh dashboard credentials
- [x] Upload ISOs to new hdd-store
- [x] Recreate DC-01 on SSD
- [x] Install Windows Server 2025
- [x] Base-configure DC-01 (hostname, IP, drivers, QEMU agent)
- [x] Install AD DS and DNS roles
- [x] Promote corp.lab forest on DC-01
- [x] Configure DNS (self-referencing, forwarder to OPNsense)
- [x] Verify AD and DNS with full verification block
- [x] Create OUs, users, groups and capture verification output


---

## Phase 4 - Core Identity Layer Established

This phase ended up being bigger than expected, but it fixed two major gaps at the same time.

First, the lab now has an identity backbone. corp.lab exists, DC-01 is online as the first domain controller, AD DS is running, and DNS for the Lab LAN is in place. That was the single biggest missing piece from v1.

Second, the storage design was corrected before it turned into a real problem. IR-01 was caught and rescued from the old HDD, the spinning disk was replaced with an SSD, and hdd-store is now fast enough for every Windows VM that comes next. The install speed difference was already obvious just from the Server 2025 setup.

The AD seeding work is complete: the OU structure, five user accounts, two security groups, and group memberships have all been created and verified. The lab is ready for domain-joined Windows endpoints in the next phase.

