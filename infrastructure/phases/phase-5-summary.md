# Phase 5 - Windows Endpoints

## What This Phase Was Supposed to Be

Build two Windows 11 Enterprise workstations, join them to the corp.lab domain, and instrument all three domain machines with Sysmon, advanced audit policies, and PowerShell logging so there is actual telemetry for the SOC tools to consume.

## What This Phase Actually Became

Exactly that. I built two workstations with UEFI and virtual TPM (a first for this lab), domain-joined both, deployed Sysmon deployed to all three domain machines, and a GPO pushing audit policies and PowerShell logging to both workstations. One hostname issue and one logging gotcha, but nothing that required rework.

---

## Pre-Phase 5 - Management Constraint

Like DC-01, both workstations live on the Lab LAN (vmbr1), which is not directly reachable from the Home LAN. All Phase 5 work on WS-01 and WS-02 was done through the Proxmox console.

Management constraint:
- Home LAN: 192.168.58.0/24
- Lab LAN: 10.10.10.0/24
- Direct route from Home LAN to Lab LAN: none
- WS-01 and WS-02 management method: Proxmox console only

ISOs available on hdd-store:
- Win11_24H2_English_x64.iso (used for both workstations)
- virtio-win-0.1.285.iso (used for VirtIO drivers during install)

---

## Step 5A - Create WS-01 and WS-02 in Proxmox

### Why WS-01 and WS-02 Are Different From DC-01

DC-01 used SeaBIOS (legacy BIOS) because Windows Server 2025 does not enforce TPM or UEFI requirements. Windows 11 Enterprise requires UEFI firmware, TPM 2.0, and Secure Boot. Both workstations use OVMF (UEFI) with q35 machine type and a virtual TPM. This is the first time the lab uses UEFI VMs.

### VM Specifications (Identical for Both)

WS-01:
- VM ID: 210
- Name: WS-01

WS-02:
- VM ID: 211
- Name: WS-02

Shared settings (both VMs):
- Node: pve-01
- ISO storage: hdd-store
- OS type: Microsoft Windows 11/2022/2025
- TPM: v2.0 on hdd-store
- Machine: q35
- BIOS: OVMF (UEFI)
- EFI storage: hdd-store
- Pre-Enroll keys: checked (loads Microsoft Secure Boot certificates automatically)
- SCSI controller: VirtIO SCSI single
- QEMU Agent: checked
- Disk bus: VirtIO Block
- Disk storage: hdd-store
- Disk size: 60 GiB
- Disk cache: Write back
- Discard: checked
- IO Thread: checked
- CPU type: host
- Network bridge: vmbr1
- Network model: VirtIO (paravirtualized)
- Firewall: checked

Per-VM settings (differ between workstations):

WS-01:
- CPU cores: 8
- RAM: 8 GB

WS-02:
- CPU cores: 2
- RAM: 4 GB

WS-01 was given more resources because it serves as the primary analyst-facing workstation for scenario testing. WS-02 is a secondary endpoint used for lateral movement targets and does not need the same allocation.


CPU type is set to host because Windows 11 checks for SSE4.2, PopCnt, and other features. The default kvm64 does not advertise these and the install would fail or behave incorrectly. host passes through the i5-10500T's full feature set.


### Windows 11 Installation

Both workstations followed the same install process:
- Loaded VirtIO SCSI driver during install from vioscsi > w11 > amd64
- Selected Windows 11 Enterprise
- Set computer names: WS-01 and WS-02 respectively
- Installed VirtIO guest tools and QEMU Guest Agent on both
- Set local admin passwords and saved to Lab-Secrets-OFFLINE.txt

### Static IP Configuration

WS-01:
- IP address: 10.10.10.10
- Subnet mask: 255.255.255.0
- Default gateway: 10.10.10.1
- Preferred DNS: 10.10.10.5
- Alternate DNS: 10.10.10.1

WS-02:
- IP address: 10.10.10.11
- Subnet mask: 255.255.255.0
- Default gateway: 10.10.10.1
- Preferred DNS: 10.10.10.5
- Alternate DNS: 10.10.10.1

DC-01 (10.10.10.5) is the preferred DNS because it is authoritative for corp.lab. OPNsense (10.10.10.1) is the fallback for internet resolution. This is the number one reason domain joins fail in labs: the workstation cannot find the domain because it is asking a DNS server that has never heard of corp.lab.

### Connectivity Verification (Both Workstations - Identical Results)

- [x] ping 10.10.10.1 - reply from gateway
- [x] ping 10.10.10.5 - reply from DC-01
- [x] nslookup corp.lab - returned 10.10.10.5
- [x] ping 8.8.8.8 - reply (internet reachable)
- [x] nslookup google.com - resolved (DNS forwarding working)

### Domain Join

Steps followed on each workstation:
1. Right-click Start, System, Domain or workgroup, Change
2. Selected Domain, typed corp.lab
3. Credentials: CORP\Administrator with DC-01 admin password
4. "Welcome to the corp.lab domain" message appeared
5. Restarted

### Post-Join Verification (Run on DC-01)

    Get-ADComputer -Filter * | Select-Object Name, DistinguishedName

    Name  DistinguishedName
    ----  -----------------
    DC-01 CN=DC-01,OU=Domain Controllers,DC=corp,DC=lab
    WS-01 CN=WS-01,OU=Workstations,OU=Corp,DC=corp,DC=lab
    WS-02 CN=WS-02,OU=Workstations,OU=Corp,DC=corp,DC=lab

Both workstations in the correct OU.

### Issue #25 - WS-01 Joined Domain With Wrong Hostname in Wrong OU

WS-01 initially joined as DESKTOP-EQ0MJGF and landed in CN=Computers instead of WS-01 in OU=Workstations. Windows 11 OOBE assigned a random hostname before the manual rename took effect, or the rename did not persist before domain join.

I applied the following fix:
- Renamed with Rename-Computer -NewName WS-01 -DomainCredential CORP\Administrator -Restart
- Moved AD object with Get-ADComputer WS-01 | Move-ADObject -TargetPath "OU=Workstations,OU=Corp,DC=corp,DC=lab"
- Deleted the stale DESKTOP-EQ0MJGF computer object from CN=Computers

After the fix, Get-ADComputer confirmed WS-01 in the correct OU.

---

## Step 5B - Install Sysmon on WS-01, WS-02, and DC-01

### Objective

Install Sysmon with SwiftOnSecurity's config on all three domain machines to capture process creation, network connections, file changes, and registry changes. Without Sysmon, the default Windows logs miss most of what matters for detection.

### Installation Steps (Identical on All Three Machines):

1. Downloaded Sysmon binary from https://download.sysinternals.com/files/Sysmon.zip
2. Downloaded SwiftOnSecurity config from https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml
3. Extracted to C:\Tools\Sysmon\
4. Installed with: .\Sysmon64.exe -accepteula -i sysmonconfig-export.xml

### Verification

- [x] WS-01: Get-Service Sysmon64 showed Running, Event ID 1 and Event ID 3 generating
- [x] WS-02: Get-Service Sysmon64 showed Running, events generating
- [x] DC-01: Get-Service Sysmon64 showed Running, events generating

Log location: Microsoft-Windows-Sysmon/Operational. This is where Wazuh will pull Sysmon events in a later phase.

SwiftOnSecurity's config is the industry standard starting point for Sysmon. It filters out known-good noise while capturing the events that matter for detection. Sysmon on DC-01 is important because it captures authentication-related process activity, which is critical for detecting lateral movement.

---

## Step 5C - Configure Audit Policies and PowerShell Logging via GPO

### Objective

Configure advanced audit policies, command line logging, and PowerShell script block and module logging via Group Policy. The GPO is linked to OU=Workstations so it pushes automatically from DC-01 to both workstations.

### GPO Details

- GPO name: Workstation-Logging-Policy
- Linked to: OU=Workstations,OU=Corp,DC=corp,DC=lab
- Created on: DC-01 via gpmc.msc

### Advanced Audit Policy Configuration

Account Logon:
- Audit Credential Validation: Success and Failure

Logon/Logoff:
- Audit Logon: Success and Failure (Event IDs 4624, 4625)
- Audit Logoff: Success
- Audit Special Logon: Success (Event ID 4672)

Object Access:
- Audit File System: Success and Failure (Event ID 4663)

Privilege Use:
- Audit Sensitive Privilege Use: Success and Failure (Event IDs 4673, 4674)

Detailed Tracking:
- Audit Process Creation: Success (Event ID 4688)

### Additional GPO Settings

Include command line in process creation events: Enabled
- Path: Computer Config > Admin Templates > System > Audit Process Creation
- Without this, Event 4688 only shows which process started. With it, you see the full command line including Base64-encoded attack payloads.

Turn on PowerShell Script Block Logging: Enabled
- Path: Computer Config > Admin Templates > Windows Components > Windows PowerShell
- Creates Event 4104, which captures full text of every PowerShell script before execution, even through obfuscation.

Turn on Module Logging: Enabled (Module: *)
- Path: Computer Config > Admin Templates > Windows Components > Windows PowerShell
- Logs all PowerShell modules for maximum visibility.

### Audit Policy Verification (Both Workstations - Identical Output)

    auditpol /get /category:*

- [x] Credential Validation: Success and Failure
- [x] Logon: Success and Failure
- [x] Logoff: Success
- [x] Special Logon: Success
- [x] File System: Success and Failure
- [x] Sensitive Privilege Use: Success and Failure
- [x] Process Creation: Success

### Script Block Logging Verification (Event 4104)

WS-01 test:

    Write-Output "4104 Test After Fresh Session"

Event Viewer showed Event 4104 with:

    Creating Scriptblock text: Write-Output "4104 Test After Fresh Session"

WS-02: same test, same result. Event 4104 confirmed on both.

### Command Line Logging Verification (Event 4688)

Process Command Line field populated in Event 4688 on WS-01:

    Process Command Line: C:\WINDOWS\system32\sppsvc.exe
    Process Command Line: \??\C:\WINDOWS\system32\conhost.exe 0xffffffff -ForceV1
    Process Command Line: "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe"

Without the GPO setting, those fields would be blank.

### GPO Application Verification

- [x] WS-01: gpresult /r /scope:computer showed Workstation-Logging-Policy under Applied Group Policy Objects
- [x] WS-02: gpresult /r /scope:computer showed Workstation-Logging-Policy under Applied Group Policy Objects
- [x] gpupdate /force completed successfully on both

### Issue #26 - PowerShell Script Block Logging Not Generating Events

After the GPO was applied and the registry key EnableScriptBlockLogging = 1 was confirmed present, Event 4104 still was not appearing. Script Block Logging only activates in PowerShell sessions started after the registry key is written. The GPO applied mid-session, meaning the running PowerShell instance was started before the key existed.

I applied the following fix:
- Closed PowerShell completely
- Opened a new session as Administrator
- Event 4104 immediately appeared

This is a common gotcha. The logging hooks only activate when PowerShell initializes, not when the registry changes underneath a running session.

---

## Step 5D - Phase 5 Final Verification

### All Phase 5 Deliverables Confirmed

- [x] WS-01 built (VM 210) - Windows 11 Enterprise, OVMF/q35/TPM 2.0, 60 GB on hdd-store
- [x] WS-02 built (VM 211) - Windows 11 Enterprise, OVMF/q35/TPM 2.0, 60 GB on hdd-store
- [x] WS-01 static IP: 10.10.10.10/24, gateway 10.10.10.1, DNS 10.10.10.5
- [x] WS-02 static IP: 10.10.10.11/24, gateway 10.10.10.1, DNS 10.10.10.5
- [x] Both domain joined to corp.lab in OU=Workstations
- [x] Sysmon installed with SwiftOnSecurity config on WS-01, WS-02, and DC-01
- [x] Workstation-Logging-Policy GPO created and linked to OU=Workstations
- [x] Advanced audit policies verified via auditpol /get /category:* on both workstations
- [x] PowerShell Script Block Logging (Event 4104) verified on both workstations
- [x] PowerShell Module Logging enabled with * wildcard
- [x] Command Line in Process Creation Events (Event 4688) verified
- [x] VirtIO guest tools and QEMU agent installed on both workstations
- [x] Credentials saved to Lab-Secrets-OFFLINE.txt

### Final Logging Architecture

Sysmon (SwiftOnSecurity config):
- Captures: process creation, network connections, file changes, registry changes
- Log: Microsoft-Windows-Sysmon/Operational
- Deployed to: WS-01, WS-02, DC-01

Advanced Audit Policies:
- Captures: logon (4624/4625), privilege use (4673/4674), process creation (4688), file access (4663)
- Log: Windows Security log
- Deployed to: WS-01, WS-02 (via GPO)

PowerShell Script Block Logging:
- Captures: full text of every PowerShell script executed
- Log: Microsoft-Windows-PowerShell/Operational (Event 4104)
- Deployed to: WS-01, WS-02 (via GPO)

PowerShell Module Logging:
- Captures: all PowerShell module activity
- Log: Microsoft-Windows-PowerShell/Operational
- Deployed to: WS-01, WS-02 (via GPO)

Command Line Logging:
- Captures: full command line in process creation events
- Log: Windows Security log (Event 4688)
- Deployed to: WS-01, WS-02 (via GPO)

### Final Domain Architecture

    Get-ADComputer -Filter * | Select-Object Name, DistinguishedName

    Name  DistinguishedName
    ----  -----------------
    DC-01 CN=DC-01,OU=Domain Controllers,DC=corp,DC=lab
    WS-01 CN=WS-01,OU=Workstations,OU=Corp,DC=corp,DC=lab
    WS-02 CN=WS-02,OU=Workstations,OU=Corp,DC=corp,DC=lab

### VM Configuration Comparison

FW-01: SeaBIOS, i440fx, no TPM, default CPU, default cache, discard on, no IO thread
SOC-01: SeaBIOS, i440fx, no TPM, host CPU, write back cache, discard on, IO thread on
IR-01: SeaBIOS, i440fx, no TPM, host CPU, write back cache, discard on, IO thread on
DOC-01: SeaBIOS, i440fx, no TPM, host CPU, write back cache, discard on, IO thread on
DC-01: SeaBIOS, i440fx, no TPM, host CPU, write back cache, discard on, IO thread on
WS-01: OVMF (UEFI), q35, TPM v2.0, host CPU, write back cache, discard on, IO thread on
WS-02: OVMF (UEFI), q35, TPM v2.0, host CPU, write back cache, discard on, IO thread on

WS-01 and WS-02 are the only VMs using UEFI, q35, and TPM. That is entirely because Windows 11 requires it.

---

## SSD Store Usage After Phase 5

VMs on SSD (hdd-store):
- DC-01: 60 GiB
- WS-01: 60 GiB
- WS-02: 60 GiB
- Total provisioned: 180 GiB

ATK-01 will be added in a later phase. Plenty of space remaining on the 469 GB SSD.

---

## Issues Resolved in Phase 5

Issue #25 - WS-01 joined domain with wrong hostname in wrong OU
- WS-01 joined as DESKTOP-EQ0MJGF and landed in CN=Computers instead of OU=Workstations
- Windows 11 OOBE assigned a random hostname before the manual rename took effect
- Renamed with Rename-Computer, moved AD object to correct OU, deleted stale computer object
- Get-ADComputer confirmed WS-01 in OU=Workstations after fix

Issue #26 - PowerShell Script Block Logging not generating events despite GPO applied
- Registry key EnableScriptBlockLogging = 1 was present but Event 4104 was not appearing
- Script Block Logging only activates in PowerShell sessions started after the registry key is written
- The GPO applied mid-session so the running instance never picked up the change
- Closed PowerShell completely and opened a new session. Event 4104 immediately appeared

---

## Phase 5 Status

- [x] Create WS-01 (VM 210) with OVMF/q35/TPM 2.0
- [x] Create WS-02 (VM 211) with OVMF/q35/TPM 2.0
- [x] Install Windows 11 Enterprise on both
- [x] Install VirtIO guest tools and QEMU agent on both
- [x] Configure static IPs (10.10.10.10 and 10.10.10.11)
- [x] Set DNS to DC-01 primary with OPNsense fallback
- [x] Domain join both to corp.lab
- [x] Verify both in OU=Workstations (fix WS-01 hostname issue)
- [x] Install Sysmon with SwiftOnSecurity config on WS-01, WS-02, and DC-01
- [x] Create Workstation-Logging-Policy GPO linked to OU=Workstations
- [x] Configure advanced audit policies in GPO
- [x] Enable command line in process creation events
- [x] Enable PowerShell Script Block Logging
- [x] Enable PowerShell Module Logging with * wildcard
- [x] Verify audit policies with auditpol on both workstations
- [x] Verify Event 4104 generating on both workstations
- [x] Verify Event 4688 command line field populated
- [x] Verify GPO applied with gpresult on both workstations
- [x] Save all credentials to Lab-Secrets-OFFLINE.txt

---

## Phase 5 - Windows Endpoints Built and Instrumented

Both Windows 11 Enterprise workstations are online, domain-joined, and generating telemetry from three separate logging layers.

Sysmon captures what processes do: creation, network connections, file and registry changes. The advanced audit policies capture who authenticated and what privileges were used. PowerShell logging captures the exact commands attackers run, even through obfuscation. Together, these three layers give the SOC tools something meaningful to work with.

The key technical difference from every previous VM in this lab is the UEFI stack. Windows 11 requires UEFI firmware, TPM 2.0, and Secure Boot, which meant switching from SeaBIOS/i440fx to OVMF/q35 with a virtual TPM. In an interview, I can explain why WS-01 uses a different BIOS and machine type than DC-01 — it demonstrates my understanding of modern platform security requirements rather than just clicking through defaults.

All telemetry is being generated locally on each machine. The next step is deploying Wazuh agents to forward these events to SOC-01 for centralized detection.

