# Troubleshooting Log — SOC Homelab v2

Every problem I encountered and resolved during my v2 homelab build.

---

## Phase 1 — Platform Rebuild

### 1. SSH Host Key Mismatch After Fresh Install
- **Phase:** 1 (Post-install verification)
- **Symptom:** `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` when SSH to 192.168.58.29
- **Root cause:** Main PC still had old v1 SSH host keys in known_hosts; fresh Proxmox install generated new keys
- **Fix:** `ssh-keygen -R 192.168.58.29` removed 3 old key entries, then reconnected and accepted new key
- **What I demonstrated:** My understanding of SSH host key verification — distinguishing real attacks from expected key changes

### 2. isos/ Folder Almost Committed to Git
- **Phase:** 1 (Documentation commit)
- **Symptom:** `git status` showed unexpected `isos/` folder staged for commit
- **Root cause:** v1 ISO files (multi-GB) placed in the v2 project folder
- **Fix:** Added `isos/` to `.gitignore`, verified with `git status` — folder disappeared from tracking
- **What I demonstrated:** Git security hygiene, understanding that binary assets do not belong in version control

### 3. parted Command Not Found on Proxmox
- **Phase:** 1 (HDD configuration)
- **Symptom:** `parted: command not found` when trying to partition HDD
- **Root cause:** `parted` not included in default Proxmox 9.1 install
- **Fix:** Used `fdisk` instead — universally available on all Linux systems
- **What I demonstrated:** Knowing alternative tools, not being blocked by missing packages

### 4. fstab Modified But systemd Not Reloaded
- **Phase:** 1 (HDD permanent mount)
- **Symptom:** `mount -a` showed hint: "your fstab has been modified but systemd still uses the old version"
- **Root cause:** systemd caches mount units and does not auto-detect fstab changes
- **Fix:** Ran `systemctl daemon-reload` to sync systemd with updated fstab
- **What I demonstrated:** Understanding the relationship between fstab and systemd mount management

### 5. vmbr1 Not Written to Config File
- **Phase:** 1 (Lab LAN bridge creation)
- **Symptom:** `cat /etc/network/interfaces` showed no vmbr1 entry after creating it in web UI
- **Root cause:** Configuration created in web UI but "Apply Configuration" banner not clicked
- **Fix:** Clicked "Apply Configuration" in Proxmox web UI, re-verified file
- **What I demonstrated:** Understanding that GUI changes are not persistent until explicitly applied

---

## Phase 2 — OPNsense Firewall

### 6. OPNsense ISO Was bz2 Compressed
- **Phase:** 2 (Pre-build ISO verification)
- **Symptom:** ISO file on main PC was a directory (`d-----` mode) and a `.bz2` archive
- **Root cause:** OPNsense distributes ISOs in bz2 compressed format; extraction created an accidental directory
- **Fix:** Removed accidental directory, decompressed `.bz2` with 7-Zip, verified resulting ISO was 2.1 GB file
- **What I demonstrated:** File type verification — check actual file type, not just filename

### 7. Both NICs Assigned to Same Bridge (vmbr0)
- **Phase:** 2 (FW-01 VM creation)
- **Symptom:** Both net0 and net1 showed `bridge=vmbr0` in Hardware tab
- **Root cause:** When adding the second NIC, vmbr0 was selected instead of vmbr1
- **Fix:** Edited net1 in Proxmox Hardware tab, changed bridge from vmbr0 to vmbr1
- **What I demonstrated:** Verifying exact configuration details — having the right number of components does not mean they are configured correctly

### 8. GPT Partition Failed with SeaBIOS
- **Phase:** 2 (OPNsense install)
- **Symptom:** `error mounting partition /mnt/boot/efi: mount_msdosfs: /dev/vtbd0p1: Invalid argument`
- **Root cause:** GPT creates an EFI System Partition, but VM uses SeaBIOS (legacy BIOS) which has no use for EFI
- **Fix:** Re-ran installer, selected MBR partition scheme instead of GPT
- **Lesson:** Partition scheme must match boot firmware — SeaBIOS requires MBR, OVMF/UEFI requires GPT
- **What I demonstrated:** Understanding the relationship between BIOS firmware and partition schemes

### 9. OPNsense Interface Assignment Backwards
- **Phase:** 2 (OPNsense first boot)
- **Symptom:** LAN assigned to vtnet0 (vmbr0/Home LAN) and WAN assigned to vtnet1 (vmbr1/Lab LAN)
- **Root cause:** OPNsense defaults first NIC to LAN and second to WAN, regardless of actual bridge mapping
- **Fix:** Used console option 1 (Assign interfaces) to swap: vtnet0 → WAN, vtnet1 → LAN
- **What I demonstrated:** Understanding NIC-to-bridge mapping in virtualized firewalls

### 10. WAN GUI Access Blocked After Config Reload
- **Phase:** 2 (OPNsense setup wizard)
- **Symptom:** Browser timeout on https://192.168.58.123 after wizard reload
- **Root cause:** OPNsense blocks WAN-side GUI access by default; `pfctl -d` workaround was temporary and reset on reload
- **Fix:** Documented as lab management exception; use `pfctl -d` from console before GUI access, or access from LAN-side VM after Phase 5
- **Alternative:** Firewall rule + Listen Interfaces change attempted but OPNsense internal rule generation still blocks WAN GUI
- **What I demonstrated:** Understanding firewall zone concepts — WAN-side management is deliberately restricted by design

---

## Phase 3 — SOC Tools

### 11. Ubuntu Subnet Format Error
- **Phase:** 3A (SOC-01 build)
- **Symptom:** Ubuntu installer error: `192.168.58.60 is not contained in 255.255.255.0/24`
- **Root cause:** Used subnet mask format instead of CIDR network notation
- **Fix:** Enter `192.168.58.0/24` (not `255.255.255.0/24`)
- **What I demonstrated:** CIDR notation understanding

### 12. QEMU Guest Agent Scary Output
- **Phase:** 3A (SOC-01 build)
- **Symptom:** `systemctl enable --now qemu-guest-agent` showed warnings on stderr
- **Root cause:** Normal startup output, not an actual failure
- **Fix:** Verified with `systemctl status qemu-guest-agent` — showed `active (running)`
- **What I demonstrated:** Check actual state, do not panic at stderr output

### 13. SSH Host Key Warning on All Three Servers
- **Phase:** 3D (Server hardening)
- **Symptom:** SSH host key mismatch warnings when connecting to 192.168.58.60, .61, .62
- **Root cause:** Main PC had old v1 keys for these IPs stored in known_hosts
- **Fix:** `ssh-keygen -R <IP>` for each server before connecting
- **What I demonstrated:** Same as Issue #1 — understanding SSH key verification across rebuilds

### 14. SSH Service Named ssh Not sshd on Ubuntu 24.04
- **Phase:** 3D (Server hardening)
- **Symptom:** `Failed to restart sshd.service: Unit sshd.service not found`
- **Root cause:** Ubuntu 24.04 renamed the SSH service from `sshd` to `ssh`
- **Fix:** Used `sudo systemctl restart ssh` instead of `sudo systemctl restart sshd`
- **What I demonstrated:** Reading error messages carefully; service naming varies between OS versions

### 15. Wrong Velociraptor Download (Repo URL)
- **Phase:** 3F (Velociraptor install)
- **Symptom:** Downloaded file contained HTML, not a binary
- **Root cause:** Used GitHub repo URL instead of Releases page binary URL
- **Fix:** Used GitHub API to find correct binary URL, downloaded correct asset
- **What I demonstrated:** Software distribution and supply chain awareness

### 16. Wrong Velociraptor Download (.sig File)
- **Phase:** 3F (Velociraptor install)
- **Symptom:** Downloaded file was tiny and `file` command showed "data"
- **Root cause:** Downloaded the `.sig` signature file, not the executable
- **Fix:** Selected the correct asset (binary without .sig extension), verified with `file` command
- **What I demonstrated:** File verification, understanding release artifacts

### 17. Velociraptor GUI Bound to 127.0.0.1
- **Phase:** 3F (Velociraptor install)
- **Symptom:** Could not access Velociraptor GUI from main PC browser
- **Root cause:** Config wizard set GUI bind address to `127.0.0.1:8889` — localhost only
- **Fix:** Edited `server.config.yaml`, changed GUI bind_address from `127.0.0.1` to `0.0.0.0`
- **What I demonstrated:** Network binding — 127.0.0.1 means localhost only, 0.0.0.0 means all interfaces

### 18. Velociraptor Admin Password Lost
- **Phase:** 3F (Velociraptor install)
- **Symptom:** Could not log into Velociraptor GUI — forgot password set during config wizard
- **Root cause:** Password not saved to Lab-Secrets-OFFLINE.txt at time of creation
- **Fix:** Reset with `velociraptor --config server.config.yaml user add admin --role administrator`
- **Lesson:** Record credentials at the moment of creation, not later
- **What I demonstrated:** Service account recovery, credential hygiene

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
- **What I demonstrated:** Container troubleshooting, application configuration, understanding initialization order

---

## Phase 4 — Active Directory + Storage Swap

### 20. IR-01 Disk Was on HDD — Blocked by Snapshot
- **Phase:** 4 (Disk swap — IR-01 migration to NVMe)
- **Symptom:** `qm move-disk 120 virtio0 local-lvm --delete 1` failed with "you can't move a disk with snapshots and delete the source"
- **Root cause:** `pre-velociraptor-install` snapshot from Phase 3 was never deleted after Velociraptor was validated working. Snapshots create a disk chain — the base disk cannot be deleted while a snapshot references it
- **Fix:** Deleted the stale snapshot with `qm delsnapshot 120 pre-velociraptor-install`, then re-ran the move — succeeded
- **Lesson:** Snapshot policy says "delete immediately after successful validation" — this snapshot survived because I skipped cleanup after Velociraptor installed successfully
- **What I demonstrated:** LVM thin provisioning, snapshot chain dependencies, understanding why storage operations fail when disk chains exist

### 21. Thin Pool Check Run Inside Guest Instead of on Proxmox Host
- **Phase:** 4 (Disk swap — post-migration verification)
- **Symptom:** `lvs` command returned no output or unexpected results when run on IR-01 as iradmin
- **Root cause:** LVM commands manage the hypervisor's physical storage. A guest VM only sees its own virtual disk — it has no visibility into the host's LVM thin pool
- **Fix:** Re-ran `lvs -a -o +lv_size,data_percent pve/data` on pve-01 (the Proxmox host) via SSH — returned correct thin pool data at 34.13%
- **What I demonstrated:** Understanding the boundary between hypervisor and guest — storage management happens at the host level, not inside VMs

### 22. Windows Setup Showed No Drives During DC-01 Install
- **Phase:** 4 (DC-01 Windows Server 2025 installation)
- **Symptom:** Windows installer "Where do you want to install Windows?" screen showed no disks available
- **Root cause:** Windows does not include VirtIO storage drivers natively. The VM uses a VirtIO SCSI disk, which is invisible to the Windows installer until the correct driver is loaded
- **Fix:** Clicked "Load driver" in the installer, browsed to the VirtIO ISO (virtio-win-0.1.285.iso), navigated to `vioscsi > 2k25 > amd64`, loaded the Red Hat VirtIO SCSI controller driver — the 60 GB disk appeared immediately
- **What I demonstrated:** Understanding paravirtualized storage drivers in KVM/Proxmox environments — standard procedure for any Windows VM on VirtIO

### 23. New SSD fstab Entry Almost Written With Quoted UUID
- **Phase:** 4 (Disk swap — SSD configuration)
- **Symptom:** `blkid` output included quotes around the UUID, which I was about to copy directly into `/etc/fstab`
- **Root cause:** `blkid` outputs `UUID="4047f78c-..."` with double quotes as part of its display format. `/etc/fstab` expects `UUID=4047f78c-...` without quotes. A quoted UUID in fstab causes a mount failure on boot — Proxmox would hang or drop to emergency mode
- **Fix:** Caught before writing. Removed the bad entry and wrote the correct unquoted format: `UUID=4047f78c-b51a-4a78-b4ff-b9e24d661d34 /mnt/pve/hdd-store ext4 defaults 0 2`
- **Lesson:** Always compare new fstab entries against existing working entries in the same file — the format difference is immediately visible
- **What I demonstrated:** Attention to detail in system configuration files where a single character causes boot failure

### 24. Wazuh Dashboard Credentials Not Available After Restart Cycle
- **Phase:** 4 (Post-swap service validation)
- **Symptom:** Could not log into Wazuh Dashboard at https://192.168.58.60 after bringing all VMs back online — password was not in Lab-Secrets-OFFLINE.txt
- **Root cause:** I either didn't save the Wazuh admin password from Phase 3 or saved it incorrectly to the offline secrets file
- **Fix:** Extracted `wazuh-passwords.txt` from `~/wazuh-install-files.tar` on SOC-01 using `tar -xf ~/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt` — recovered the original generated password and saved it to Lab-Secrets-OFFLINE.txt
- **Lesson:** The Wazuh installer stores all generated credentials in a tar file. This is the recovery path. But the real fix is recording credentials at the moment of creation — not after a restart reveals they're missing
- **What I demonstrated:** Service credential recovery, understanding where installation artifacts are stored

---

## Phase 5 — Windows Endpoints + Domain Join

### 25. WS-01 Joined Domain With Wrong Computer Name
- **Phase:** 5 (WS-01 domain join)
- **Symptom:** `Get-ADComputer -Filter *` on DC-01 showed `DESKTOP-EQ0MJGF` in `CN=Computers` instead of `WS-01` in `OU=Workstations`
- **Root cause:** Windows 11 OOBE assigned a random hostname before the manual rename took effect, or the rename did not persist before domain join. The computer object was created in AD with the random name and placed in the default `CN=Computers` container
- **Fix:** Renamed the computer with `Rename-Computer -NewName WS-01 -DomainCredential CORP\Administrator -Restart`, then moved the AD object with `Get-ADComputer WS-01 | Move-ADObject -TargetPath "OU=Workstations,OU=Corp,DC=corp,DC=lab"`
- **Lesson:** Always verify hostname with `hostname` before domain joining. Windows 11 OOBE can silently revert or delay renames
- **What I demonstrated:** AD computer object management, understanding the difference between `CN=Computers` (default) and organizational unit placement
### 26. PowerShell Script Block Logging (Event 4104) Not Generating Events
- **Phase:** 5 (Workstation logging)
- **Symptom:** GPO applied successfully (`gpresult` confirmed), registry key `EnableScriptBlockLogging = 1` present, but `Get-WinEvent` for Event ID 4104 returned "No events were found"
- **Root cause:** Script Block Logging only activates in PowerShell sessions started after the registry key is written. The GPO applied mid-session — the running PowerShell instance was started before the key existed
- **Fix:** Closed PowerShell completely, opened a new session as Administrator. Event 4104 immediately appeared
- **Lesson:** PowerShell logging settings are read at session startup, not dynamically. Always test in a fresh session after GPO changes
- **What I demonstrated:** GPO troubleshooting methodology — verify policy applied (gpresult), verify registry written (Get-ItemProperty), verify behavior in fresh context

---

## Phase 6 — Complete Telemetry End to End

### 27. Sysmon and PowerShell Logs Not Flowing to Wazuh
- **Phase:** 6B (Log ingestion verification)
- **Symptom:** Wazuh Dashboard queries for Sysmon (`rule.groups:sysmon`) and PowerShell (`data.win.system.eventID:4104`) returned empty results, while Windows Security logs worked
- **Root cause:** Wazuh agent default `ossec.conf` does not include `Microsoft-Windows-Sysmon/Operational` or `Microsoft-Windows-PowerShell/Operational` event channels — only Security, System, and Application are monitored out of the box
- **Fix:** Manually added three `<localfile>` blocks to `C:\Program Files (x86)\ossec-agent\ossec.conf` on DC-01, WS-01, and WS-02 (Sysmon/Operational, PowerShell/Operational, Windows PowerShell legacy). Restarted agents with `Restart-Service WazuhSvc` — events began flowing immediately
- **What I demonstrated:** Understanding that SIEM agents require explicit event channel configuration; Windows event channel naming conventions

### 28. Broken Domain Trust on WS-01 (Error 1789)
- **Phase:** 6B (Log ingestion verification)
- **Symptom:** GPO could not apply Script Block Logging to WS-01; domain operations returned Error 1789 (trust relationship failure)
- **Root cause:** The secure channel between WS-01 and DC-01 broke — the machine account password stored locally no longer matched what AD expected
- **Fix:** Ran `Test-ComputerSecureChannel -Repair -Credential (Get-Credential)` with domain admin credentials, then `gpupdate /force` to re-apply GPOs
- **What I demonstrated:** Domain trust troubleshooting — identifying Error 1789 as a machine account trust issue, not a user authentication issue

### 29. Wazuh Agent Service Failed to Start (Error 1069)
- **Phase:** 6B (Log ingestion verification)
- **Symptom:** `NET START WazuhSvc` failed with Error 1069 ("The service did not start due to a logon failure")
- **Root cause:** During troubleshooting, the Wazuh service account was changed to a local admin account — wrong approach. The Wazuh agent service is designed to run as Local System
- **Fix:** Reverted the Wazuh service Log On account back to Local System via `services.msc`, then started successfully
- **What I demonstrated:** Windows service account management — understanding that security tools typically require Local System for the access they need

### 30. Event ID 4104 Dashboard Query Returned No Results
- **Phase:** 6B (Log ingestion verification)
- **Symptom:** `data.win.system.eventID:4104` query in Wazuh Dashboard returned zero hits despite PowerShell events confirmed flowing
- **Root cause:** Wazuh 4.11.2 maps Windows event fields differently than expected — `data.win.system.eventID` is not the correct field path in this version
- **Fix:** Used alternative queries that work in Wazuh 4.11.2: `agent.name:WS-01 AND *PowerShell*`, `agent.name:WS-01 AND rule.description:*powershell*`, `agent.name:WS-01 AND "4104"`. Events confirmed present — the issue was query syntax, not missing data
- **What I demonstrated:** SIEM query troubleshooting — when a specific field query fails, use broader queries to confirm data exists before assuming ingestion failure

### 31. Lab-Wide Connectivity Failure (OPNsense Default LAN Rule Missing)
- **Phase:** 6D/6E (OPNsense log forwarding / connectivity incident)
- **Symptom:** All three Windows endpoints lost internet access; endpoints could not ping each other; SOC-01 could not reach FW-01
- **Root cause:** OPNsense default "allow LAN to any" rule was missing or deleted — no LAN traffic could pass through the firewall
- **Fix:** Recreated default LAN allow rule in OPNsense: Firewall → Rules → LAN → Add (Action: Pass, Interface: LAN, Protocol: any, Source: LAN net, Destination: any)
- **What I demonstrated:** Firewall rule dependency — understanding that OPNsense default LAN rule is not hardcoded but a configurable rule that can be accidentally removed

### 32. Endpoints on Same Subnet Could Not Ping Each Other
- **Phase:** 6D/6E (Connectivity incident)
- **Symptom:** DC-01, WS-01, WS-02 on the same 10.10.10.0/24 subnet could not ping each other even after the OPNsense rule was restored
- **Root cause:** Windows Firewall was blocking inbound ICMP because the machines had reverted to the Public network profile when the domain trust broke — Public profile blocks ICMP by default
- **Fix:** Two-part fix: (1) Enabled ICMPv4 inbound rule: `Set-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)" -Enabled True -Profile Any` (2) Restored domain profile: `nltest /sc_reset:corp.lab`
- **What I demonstrated:** Layered troubleshooting — OPNsense fix restored routing but Windows Firewall was a second blocking layer; domain trust loss causes profile demotion which changes firewall behavior

### 33. Wazuh Manager Failed to Restart (Corrupted ossec.conf)
- **Phase:** 6D (OPNsense log forwarding)
- **Symptom:** `systemctl restart wazuh-manager` failed after adding the syslog `<remote>` block to `/var/ossec/etc/ossec.conf`
- **Root cause:** Browser copy-paste introduced invisible bad characters (non-breaking spaces, smart quotes, or BOM characters) into the XML config file — XML parser rejected the file
- **Fix:** Downloaded fresh default `ossec.conf` from Wazuh GitHub repository (`wget` from `wazuh/v4.11.2/etc/ossec-server.conf`), re-applied all custom changes with clean text, restored correct ownership and permissions
- **What I demonstrated:** Configuration file integrity — copy-paste from web browsers into config files is a common source of invisible character corruption

### 34. Downloaded ossec.conf Was Wrong Version (v4.9.0 vs v4.11.2)
- **Phase:** 6D (OPNsense log forwarding)
- **Symptom:** Fresh downloaded `ossec.conf` had configuration syntax that did not match the running Wazuh 4.11.2 installation
- **Root cause:** The GitHub URL used for the download pointed to the master or v4.9.0 branch instead of the v4.11.2 tag
- **Fix:** Downloaded the correct version-matched config from the v4.11.2 tag on GitHub
- **What I demonstrated:** Version awareness — configuration files must match the installed software version; always verify the download source matches your running version

### 35. archives.log Empty Despite Syslog Arriving
- **Phase:** 6D (OPNsense log forwarding)
- **Symptom:** `tcpdump` confirmed OPNsense syslog packets arriving on UDP 514, but `/var/ossec/logs/archives/archives.log` was empty
- **Root cause:** Archive logging is disabled by default in Wazuh `ossec.conf` (`<logall>no</logall>`)
- **Fix:** Added `<logall>yes</logall>` and `<logall_json>yes</logall_json>` inside the `<global>` section of `ossec.conf`, then restarted wazuh-manager
- **What I demonstrated:** Understanding the difference between alerting and archiving in Wazuh — alerts only fire when a rule matches, but archives capture everything including unmatched events

### 36. Syslog allowed-ips Pointed to LAN IP Instead of WAN
- **Phase:** 6D (OPNsense log forwarding)
- **Symptom:** Wazuh syslog `<remote>` block was configured with `<allowed-ips>10.10.10.1</allowed-ips>` (OPNsense LAN) but no syslog was being accepted
- **Root cause:** OPNsense sends syslog from its WAN interface IP (192.168.58.x on vmbr0/Home LAN), not its LAN IP (10.10.10.1 on vmbr1). SOC-01 is on the Home LAN, so syslog packets originate from the WAN side
- **Fix:** Changed `<allowed-ips>` to `192.168.58.0/24` — used /24 range instead of single IP because OPNsense WAN is DHCP-assigned and can change
- **What I demonstrated:** Understanding multi-homed device traffic sourcing — a firewall with two interfaces sends traffic from the interface closest to the destination, not necessarily the one you configured

### 37. DC-01 Not Generating PowerShell Event 4104
- **Phase:** 6F (Script Block Logging on DC-01)
- **Symptom:** DC-01 was not producing Event ID 4104 in PowerShell Operational log, while WS-01 and WS-02 were
- **Root cause:** `Workstation-Logging-Policy` GPO is linked to `OU=Workstations,OU=Corp` — DC-01 lives in `OU=Domain Controllers` and only receives Default Domain Policy and Default Domain Controllers Policy, neither of which had Script Block Logging enabled
- **Fix:** Enabled PowerShell Script Block Logging in the Default Domain Controllers Policy GPO via GPMC
- **What I demonstrated:** GPO scoping — understanding that different OUs receive different policies, and domain controllers have their own dedicated GPO

### 38. PowerShell 4104 Events in Archives But Not in Alerts
- **Phase:** 6F (Custom Wazuh rule)
- **Symptom:** `grep` on `/var/ossec/logs/archives/archives.json` showed Event 4104 entries from DC-01, but `/var/ossec/logs/alerts/alerts.json` had none
- **Root cause:** Wazuh has no built-in rule that matches PowerShell Event ID 4104 at or above the minimum alert level. Events were archived (because `<logall>yes</logall>` was enabled) but no rule promoted them to alerts
- **Fix:** Added custom rule 100010 (Level 6) to `/var/ossec/etc/rules/local_rules.xml` matching `win.system.eventID:^4104$` with MITRE T1059.001 tagging. Alerts immediately appeared under `rule.id: 100010` in the Wazuh Dashboard
- **What I demonstrated:** SIEM rule engineering — understanding the difference between log ingestion (archives) and alert generation (rules), and writing custom detection rules with MITRE ATT&CK mapping

### 39. Duplicate logall Entries in ossec.conf
- **Phase:** 6F (Config cleanup)
- **Symptom:** `/var/ossec/etc/ossec.conf` contained both `<logall>no</logall>` (from default config) and `<logall>yes</logall>` (added during Issue #35 fix)
- **Root cause:** When I fixed Issue #35, I appended the yes block without removing the existing no block from the default configuration
- **Fix:** Removed the first `<logall>no</logall>` and `<logall_json>no</logall_json>` lines; kept only the yes/yes block. Wazuh was using yes (last value wins) but the duplicate was a config hygiene issue
- **What I demonstrated:** Configuration file hygiene — duplicate or conflicting directives should be cleaned even if the runtime behavior happens to be correct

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


