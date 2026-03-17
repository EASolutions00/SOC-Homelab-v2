# Troubleshooting Log — SOC Homelab v2

Every problem encountered and resolved during the v2 homelab build.

---

## Phase 1 — Platform Rebuild

### 1. SSH Host Key Mismatch After Fresh Install
- **Phase:** 1 (Post-install verification)
- **Symptom:** `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` when SSH to 192.168.58.29
- **Root cause:** Main PC still had old v1 SSH host keys in known_hosts; fresh Proxmox install generated new keys
- **Fix:** `ssh-keygen -R 192.168.58.29` removed 3 old key entries, then reconnected and accepted new key
- **Skill demonstrated:** Understanding SSH host key verification, distinguishing real attacks from expected key changes

### 2. isos/ Folder Almost Committed to Git
- **Phase:** 1 (Documentation commit)
- **Symptom:** `git status` showed unexpected `isos/` folder staged for commit
- **Root cause:** v1 ISO files (multi-GB) placed in the v2 project folder
- **Fix:** Added `isos/` to `.gitignore`, verified with `git status` — folder disappeared from tracking
- **Skill demonstrated:** Git security hygiene, understanding that binary assets do not belong in version control

### 3. parted Command Not Found on Proxmox
- **Phase:** 1 (HDD configuration)
- **Symptom:** `parted: command not found` when trying to partition HDD
- **Root cause:** `parted` not included in default Proxmox 9.1 install
- **Fix:** Used `fdisk` instead — universally available on all Linux systems
- **Skill demonstrated:** Knowing alternative tools, not being blocked by missing packages

### 4. fstab Modified But systemd Not Reloaded
- **Phase:** 1 (HDD permanent mount)
- **Symptom:** `mount -a` showed hint: "your fstab has been modified but systemd still uses the old version"
- **Root cause:** systemd caches mount units and does not auto-detect fstab changes
- **Fix:** Ran `systemctl daemon-reload` to sync systemd with updated fstab
- **Skill demonstrated:** Understanding the relationship between fstab and systemd mount management

### 5. vmbr1 Not Written to Config File
- **Phase:** 1 (Lab LAN bridge creation)
- **Symptom:** `cat /etc/network/interfaces` showed no vmbr1 entry after creating it in web UI
- **Root cause:** Configuration created in web UI but "Apply Configuration" banner not clicked
- **Fix:** Clicked "Apply Configuration" in Proxmox web UI, re-verified file
- **Skill demonstrated:** Understanding that GUI changes are not persistent until explicitly applied

---

## Phase 2 — OPNsense Firewall

### 6. OPNsense ISO Was bz2 Compressed
- **Phase:** 2 (Pre-build ISO verification)
- **Symptom:** ISO file on main PC was a directory (`d-----` mode) and a `.bz2` archive
- **Root cause:** OPNsense distributes ISOs in bz2 compressed format; extraction created an accidental directory
- **Fix:** Removed accidental directory, decompressed `.bz2` with 7-Zip, verified resulting ISO was 2.1 GB file
- **Skill demonstrated:** File type verification — check actual file type, not just filename

### 7. Both NICs Assigned to Same Bridge (vmbr0)
- **Phase:** 2 (FW-01 VM creation)
- **Symptom:** Both net0 and net1 showed `bridge=vmbr0` in Hardware tab
- **Root cause:** When adding the second NIC, vmbr0 was selected instead of vmbr1
- **Fix:** Edited net1 in Proxmox Hardware tab, changed bridge from vmbr0 to vmbr1
- **Skill demonstrated:** Verifying exact configuration details — having the right number of components does not mean they are configured correctly

### 8. GPT Partition Failed with SeaBIOS
- **Phase:** 2 (OPNsense install)
- **Symptom:** `error mounting partition /mnt/boot/efi: mount_msdosfs: /dev/vtbd0p1: Invalid argument`
- **Root cause:** GPT creates an EFI System Partition, but VM uses SeaBIOS (legacy BIOS) which has no use for EFI
- **Fix:** Re-ran installer, selected MBR partition scheme instead of GPT
- **Lesson:** Partition scheme must match boot firmware — SeaBIOS requires MBR, OVMF/UEFI requires GPT
- **Skill demonstrated:** Understanding the relationship between BIOS firmware and partition schemes

### 9. OPNsense Interface Assignment Backwards
- **Phase:** 2 (OPNsense first boot)
- **Symptom:** LAN assigned to vtnet0 (vmbr0/Home LAN) and WAN assigned to vtnet1 (vmbr1/Lab LAN)
- **Root cause:** OPNsense defaults first NIC to LAN and second to WAN, regardless of actual bridge mapping
- **Fix:** Used console option 1 (Assign interfaces) to swap: vtnet0 → WAN, vtnet1 → LAN
- **Skill demonstrated:** Understanding NIC-to-bridge mapping in virtualized firewalls

### 10. WAN GUI Access Blocked After Config Reload
- **Phase:** 2 (OPNsense setup wizard)
- **Symptom:** Browser timeout on https://192.168.58.123 after wizard reload
- **Root cause:** OPNsense blocks WAN-side GUI access by default; `pfctl -d` workaround was temporary and reset on reload
- **Fix:** Documented as lab management exception; use `pfctl -d` from console before GUI access, or access from LAN-side VM after Phase 5
- **Alternative:** Firewall rule + Listen Interfaces change attempted but OPNsense internal rule generation still blocks WAN GUI
- **Skill demonstrated:** Understanding firewall zone concepts — WAN-side management is deliberately restricted by design

---

## Phase 3 — SOC Tools

### 11. Ubuntu Subnet Format Error
- **Phase:** 3A (SOC-01 build)
- **Symptom:** Ubuntu installer error: `192.168.58.60 is not contained in 255.255.255.0/24`
- **Root cause:** Used subnet mask format instead of CIDR network notation
- **Fix:** Enter `192.168.58.0/24` (not `255.255.255.0/24`)
- **Skill demonstrated:** CIDR notation understanding

### 12. QEMU Guest Agent Scary Output
- **Phase:** 3A (SOC-01 build)
- **Symptom:** `systemctl enable --now qemu-guest-agent` showed warnings on stderr
- **Root cause:** Normal startup output, not an actual failure
- **Fix:** Verified with `systemctl status qemu-guest-agent` — showed `active (running)`
- **Skill demonstrated:** Check actual state, do not panic at stderr output

### 13. SSH Host Key Warning on All Three Servers
- **Phase:** 3D (Server hardening)
- **Symptom:** SSH host key mismatch warnings when connecting to 192.168.58.60, .61, .62
- **Root cause:** Main PC had old v1 keys for these IPs stored in known_hosts
- **Fix:** `ssh-keygen -R <IP>` for each server before connecting
- **Skill demonstrated:** Same as Issue #1 — understanding SSH key verification across rebuilds

### 14. SSH Service Named ssh Not sshd on Ubuntu 24.04
- **Phase:** 3D (Server hardening)
- **Symptom:** `Failed to restart sshd.service: Unit sshd.service not found`
- **Root cause:** Ubuntu 24.04 renamed the SSH service from `sshd` to `ssh`
- **Fix:** Used `sudo systemctl restart ssh` instead of `sudo systemctl restart sshd`
- **Skill demonstrated:** Reading error messages carefully; service naming varies between OS versions

### 15. Wrong Velociraptor Download (Repo URL)
- **Phase:** 3F (Velociraptor install)
- **Symptom:** Downloaded file contained HTML, not a binary
- **Root cause:** Used GitHub repo URL instead of Releases page binary URL
- **Fix:** Used GitHub API to find correct binary URL, downloaded correct asset
- **Skill demonstrated:** Software distribution and supply chain awareness

### 16. Wrong Velociraptor Download (.sig File)
- **Phase:** 3F (Velociraptor install)
- **Symptom:** Downloaded file was tiny and `file` command showed "data"
- **Root cause:** Downloaded the `.sig` signature file, not the executable
- **Fix:** Selected the correct asset (binary without .sig extension), verified with `file` command
- **Skill demonstrated:** File verification, understanding release artifacts

### 17. Velociraptor GUI Bound to 127.0.0.1
- **Phase:** 3F (Velociraptor install)
- **Symptom:** Could not access Velociraptor GUI from main PC browser
- **Root cause:** Config wizard set GUI bind address to `127.0.0.1:8889` — localhost only
- **Fix:** Edited `server.config.yaml`, changed GUI bind_address from `127.0.0.1` to `0.0.0.0`
- **Skill demonstrated:** Network binding — 127.0.0.1 means localhost only, 0.0.0.0 means all interfaces

### 18. Velociraptor Admin Password Lost
- **Phase:** 3F (Velociraptor install)
- **Symptom:** Could not log into Velociraptor GUI — forgot password set during config wizard
- **Root cause:** Password not saved to Lab-Secrets-OFFLINE.txt at time of creation
- **Fix:** Reset with `velociraptor --config server.config.yaml user add admin --role administrator`
- **Lesson:** Record credentials at the moment of creation, not later
- **Skill demonstrated:** Service account recovery, credential hygiene

### 19. BookStack APP_KEY Missing (Multiple Failed Attempts)
- **Phase:** 3G (BookStack install)
- **Symptom:** Container logs: `The application key is missing, halting init!`
- **Root cause:** Multiple compounding errors across 6 attempts:
  1. No APP_KEY provided on first boot
  2. Wrong DB variable names (DB_USER/DB_PASS instead of DB_USERNAME/DB_PASSWORD)
  3. LinuxServer MariaDB image failed to create user account
  4. Stale data from failed first boots persisted in Docker volumes
  5. Placeholder key pasted instead of real generated key
- **Fix:** Generated real APP_KEY before composing, used official `mariadb:10.11` image, used correct variable names, wiped volumes before each retry, verified all values before the "sacred first boot"
- **Lesson:** Docker containers initialize databases on first boot — if the first boot fails, volumes retain broken state. Get everything right BEFORE the first `docker-compose up`
- **Skill demonstrated:** Container troubleshooting, application configuration, understanding initialization order

## Phase 4 — Active Directory + Storage Swap

### 20. IR-01 Disk Was on HDD — Blocked by Snapshot
- **Phase:** 4 (Disk swap — IR-01 migration to NVMe)
- **Symptom:** `qm move-disk 120 virtio0 local-lvm --delete 1` failed with "you can't move a disk with snapshots and delete the source"
- **Root cause:** `pre-velociraptor-install` snapshot from Phase 3 was never deleted after Velociraptor was validated working. Snapshots create a disk chain — the base disk cannot be deleted while a snapshot references it
- **Fix:** Deleted the stale snapshot with `qm delsnapshot 120 pre-velociraptor-install`, then re-ran the move — succeeded
- **Lesson:** Snapshot policy says "delete immediately after successful validation" — this snapshot survived because cleanup was skipped after Velociraptor installed successfully
- **Skill demonstrated:** LVM thin provisioning, snapshot chain dependencies, understanding why storage operations fail when disk chains exist

### 21. Thin Pool Check Run Inside Guest Instead of on Proxmox Host
- **Phase:** 4 (Disk swap — post-migration verification)
- **Symptom:** `lvs` command returned no output or unexpected results when run on IR-01 as iradmin
- **Root cause:** LVM commands manage the hypervisor's physical storage. A guest VM only sees its own virtual disk — it has no visibility into the host's LVM thin pool
- **Fix:** Re-ran `lvs -a -o +lv_size,data_percent pve/data` on pve-01 (the Proxmox host) via SSH — returned correct thin pool data at 34.13%
- **Skill demonstrated:** Understanding the boundary between hypervisor and guest — storage management happens at the host level, not inside VMs

### 22. Windows Setup Showed No Drives During DC-01 Install
- **Phase:** 4 (DC-01 Windows Server 2025 installation)
- **Symptom:** Windows installer "Where do you want to install Windows?" screen showed no disks available
- **Root cause:** Windows does not include VirtIO storage drivers natively. The VM uses a VirtIO SCSI disk, which is invisible to the Windows installer until the correct driver is loaded
- **Fix:** Clicked "Load driver" in the installer, browsed to the VirtIO ISO (virtio-win-0.1.285.iso), navigated to `vioscsi > 2k25 > amd64`, loaded the Red Hat VirtIO SCSI controller driver — the 60 GB disk appeared immediately
- **Skill demonstrated:** Understanding paravirtualized storage drivers in KVM/Proxmox environments — standard procedure for any Windows VM on VirtIO

### 23. New SSD fstab Entry Almost Written With Quoted UUID
- **Phase:** 4 (Disk swap — SSD configuration)
- **Symptom:** `blkid` output included quotes around the UUID, which were about to be copied directly into `/etc/fstab`
- **Root cause:** `blkid` outputs `UUID="4047f78c-..."` with double quotes as part of its display format. `/etc/fstab` expects `UUID=4047f78c-...` without quotes. A quoted UUID in fstab causes a mount failure on boot — Proxmox would hang or drop to emergency mode
- **Fix:** Caught before writing. Removed the bad entry and wrote the correct unquoted format: `UUID=4047f78c-b51a-4a78-b4ff-b9e24d661d34 /mnt/pve/hdd-store ext4 defaults 0 2`
- **Lesson:** Always compare new fstab entries against existing working entries in the same file — the format difference is immediately visible
- **Skill demonstrated:** Attention to detail in system configuration files where a single character causes boot failure

### 24. Wazuh Dashboard Credentials Not Available After Restart Cycle
- **Phase:** 4 (Post-swap service validation)
- **Symptom:** Could not log into Wazuh Dashboard at https://192.168.58.60 after bringing all VMs back online — password was not in Lab-Secrets-OFFLINE.txt
- **Root cause:** The Wazuh admin password generated during Phase 3 installation was either not saved or saved incorrectly to the offline secrets file
- **Fix:** Extracted `wazuh-passwords.txt` from `~/wazuh-install-files.tar` on SOC-01 using `tar -xf ~/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt` — recovered the original generated password and saved it to Lab-Secrets-OFFLINE.txt
- **Lesson:** The Wazuh installer stores all generated credentials in a tar file. This is the recovery path. But the real fix is recording credentials at the moment of creation — not after a restart reveals they're missing
- **Skill demonstrated:** Service credential recovery, understanding where installation artifacts are stored

---

## v1 Reference Issues

These issues occurred during the v1 homelab build and directly informed v2 design decisions.

### v1-1. Thin Pool Overprovisioning
- **v1 Phase:** 4 (VICTIM-01 snapshot)
- **Symptom:** Thin pool warnings about volume sizes exceeding pool and VG
- **Fix:** Deleted RAM states, removed stale snapshots, pool dropped from 83% to 65%
- **v2 Impact:** Strict snapshot policy — never include RAM, delete immediately after validation

### v1-2. Thin Pool Full — Snapshot Creation Failed
- **v1 Phase:** 4 (VICTIM-02 snapshot)
- **Symptom:** Cannot create new thin volume, pool at ~100%
- **Fix:** Extended thin pool with remaining PV reserve
- **v2 Impact:** Two-disk storage architecture, on-demand VMs on HDD, thin pool monitoring from day one

### v1-3. .gitignore Named Incorrectly (.gitignore.md)
- **v1 Phase:** 4 (GitHub push)
- **Symptom:** Lab-Secrets-OFFLINE.txt staged for commit
- **Fix:** Renamed to `.gitignore` (no extension)
- **v2 Impact:** .gitignore verified as first file in repo, checked with `git status` before every commit

### v1-4. Cannot Access OPNsense Web GUI from Main PC
- **v1 Phase:** 5 (OPNsense configuration)
- **Symptom:** Browser timeout on OPNsense WAN IP
- **Fix:** Enabled WAN HTTPS access rule (partially worked)
- **v2 Impact:** Documented as known limitation; use pfctl -d workaround or access from LAN-side VM

### v1-5. Main PC Cannot Reach OPNsense LAN or Lab VMs
- **v1 Phase:** 5 (OPNsense configuration)
- **Symptom:** Main PC cannot ping 10.10.10.x
- **Root cause:** Home router has no route to 10.10.10.0/24; NAT is one-directional
- **v2 Impact:** Accepted as design constraint — Lab LAN is intentionally isolated from Home LAN

