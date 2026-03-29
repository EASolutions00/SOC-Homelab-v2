# Phase 6 — Complete Telemetry End to End

## Overview

In Phase 6, I connected the telemetry pipeline built in previous phases — deploying Wazuh agents and Velociraptor clients on all Windows endpoints, verifying that Sysmon, Windows Security, and PowerShell logs are ingested, and forwarding OPNsense firewall logs to the SIEM.

---

## Step 6A — Deploy Wazuh Agents on DC-01, WS-01, WS-02

### Objective
Install and enroll Wazuh agents on all three Windows machines so SOC-01 (Wazuh SIEM) begins receiving endpoint telemetry.

### Pre-Flight Connectivity Check (Run on WS-01 Before Installing)

| Test | Command | Expected Result |
|------|---------|-----------------|
| Port 1514 (event forwarding) | `Test-NetConnection -ComputerName 192.168.58.60 -Port 1514` | TcpTestSucceeded : True |
| Port 1515 (agent enrollment) | `Test-NetConnection -ComputerName 192.168.58.60 -Port 1515` | TcpTestSucceeded : True |

Both ports passed on all machines. No OPNsense firewall issues — I confirmed everything was ready to install.

### Installation Method
Generated install command from Wazuh Dashboard:

    Wazuh Dashboard → Server management → Endpoints Summary → Deploy new agent
    OS: Windows | Architecture: x86_64 | Manager IP: 192.168.58.60

| Machine | Agent Name | Installer | Start Command |
|---------|-----------|-----------|---------------|
| WS-01 | WS-01 | Dashboard-generated MSI | NET START WazuhSvc |
| WS-02 | WS-02 | Dashboard-generated MSI | NET START WazuhSvc |
| DC-01 | DC-01 | Same MSI (works on Server 2025) | NET START WazuhSvc |

### Verification
- All three agents show **Active** in Wazuh Dashboard → Server management → Endpoints Summary
- Manager address confirmed on each machine:
  `Get-Content "C:\Program Files (x86)\ossec-agent\ossec.conf" | Select-String "address"`
  Expected: `<address>192.168.58.60</address>`

### Issues Resolved
None — pre-flight connectivity was clean. Agents enrolled successfully on first attempt.

---

## Step 6B — Verify Log Ingestion in Wazuh Dashboard

### Objective
Confirm that Sysmon, Windows Security, and PowerShell Script Block logs are actually flowing into SOC-01 — not just agent-connected but truly ingested.

### Initial Results (Before Config Fix)

| Log Source | Query | Result |
|-----------|-------|--------|
| Windows Security | `agent.name:WS-01 AND rule.groups:windows` | ✅ Events found |
| Sysmon | `agent.name:WS-01 AND rule.groups:sysmon` | ❌ Empty |
| PowerShell 4104 | `agent.name:WS-01 AND data.win.system.eventID:4104` | ❌ Empty |

### Fix — Add Missing Event Channels to Agent Config
The Wazuh agent does not monitor Sysmon or PowerShell channels by default. Added manually to `C:\Program Files (x86)\ossec-agent\ossec.conf` on WS-01, WS-02, and DC-01:

```xml
<!-- Sysmon Operational Log -->
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>

<!-- PowerShell Script Block Logging -->
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>

<!-- Windows PowerShell (legacy engine) -->
<localfile>
  <location>Windows PowerShell</location>
  <log_format>eventchannel</log_format>
</localfile>
```

I restarted the agent after each change: `Restart-Service WazuhSvc`

### Results After Config Fix

| Log Source | Query | Result |
|-----------|-------|--------|
| Windows Security | `agent.name:WS-01 AND rule.groups:windows` | ✅ Working |
| Sysmon | `agent.name:WS-01 AND rule.groups:sysmon` | ✅ Working |
| PowerShell 4104 | `agent.name:WS-01 AND *PowerShell*` | ✅ Working (see note below) |

### Note on PowerShell 4104 Query
The field path `data.win.system.eventID:4104` did not return results in Wazuh 4.11.2 — a known field mapping quirk. Correct working queries:

- `agent.name:WS-01 AND *PowerShell*`
- `agent.name:WS-01 AND rule.description:*powershell*`
- `agent.name:WS-01 AND "4104"`

Events were confirmed flowing after agent restart and fresh PowerShell execution.

### Issues Resolved

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | Sysmon and PowerShell logs not flowing | Agent ossec.conf did not include those event channels by default | Manually added three `<localfile>` blocks to agent config on all three machines |
| 2 | Broken domain trust on WS-01 (Error 1789) | Domain trust relationship failed — GPO couldn't apply Script Block Logging | Ran `Test-ComputerSecureChannel -Repair` with domain admin credentials, then `gpupdate /force` |
| 3 | Wazuh service failed to start with Error 1069 | Attempted to change Wazuh service account to local admin — wrong approach | Reverted Wazuh service account back to Local System via services.msc |
| 4 | Event ID 4104 query returned no results in Dashboard | Wrong field path for Wazuh 4.11.2 | Used wildcard queries (`*PowerShell*`) to confirm events, identified correct field path |

### Verification Checklist
- [x] Windows Security logs (4624, 4625, 4688) flowing from DC-01, WS-01, WS-02
- [x] Sysmon logs (Event ID 1, 3, 7, etc.) flowing from WS-01, WS-02, DC-01
- [x] PowerShell Script Block Logging (Event ID 4104) flowing from all three endpoints
- [x] All three agents show Active in Wazuh Dashboard

---

## Step 6C — Enroll Velociraptor Clients on DC-01, WS-01, WS-02

### Objective
Deploy Velociraptor agents on all three Windows endpoints to enable on-demand forensic collection and live endpoint hunting through IR-01.

### Result
- I enrolled Velociraptor clients on DC-01, WS-01, WS-02 — all showing connected ✅
- I encountered no significant issues in this step

---

## Step 6D — Forward OPNsense Logs to Wazuh

### Objective
Configure OPNsense (FW-01) to send syslog to SOC-01 so firewall events (blocked connections, NAT events, interface traffic) appear in the SIEM.

### Network Context
OPNsense has two interfaces:

| Interface | IP | Bridge |
|-----------|-----|--------|
| LAN | 10.10.10.1 | vmbr1 |
| WAN | DHCP (192.168.58.x) | vmbr0 |

SOC-01 is on 192.168.58.60. OPNsense sends syslog from its **WAN IP** — not its LAN IP. This was the root cause of the initial failure.

### OPNsense Configuration
`System → Settings → Logging / Targets → + Add`

| Field | Value |
|-------|-------|
| Enabled | ✅ |
| Transport | UDP |
| Hostname | 192.168.58.60 (SOC-01) |
| Port | 514 |
| Description | Wazuh SIEM |

### Wazuh Manager Configuration (SOC-01)
Added syslog `<remote>` block to `/var/ossec/etc/ossec.conf`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>192.168.58.0/24</allowed-ips>
</remote>
```

Note: `/24` subnet used instead of a single IP because FW-01's WAN is DHCP-assigned and can change.

I also enabled archive logging inside the `<global>` section:

```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

### Issues Resolved

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | Lab-wide connectivity failure mid-phase (no internet, endpoints couldn't ping each other) | OPNsense default LAN allow rule was missing or deleted | Recreated "Default allow LAN to any" rule in OPNsense → Firewall → Rules → LAN |
| 2 | Endpoints on same subnet couldn't ping each other | Windows Firewall blocking inbound ICMP — machines reverted to "Public" profile when domain trust broke | Enabled ICMPv4 inbound rule on all machines; forced domain rediscovery with `nltest /sc_reset:corp.lab` |
| 3 | Wazuh manager failed to restart after first syslog config edit | ossec.conf corrupted — browser copy-paste introduced invisible bad characters | Downloaded fresh default config from GitHub (`wget wazuh/v4.11.2/etc/ossec-server.conf`), re-applied with correct ownership/permissions |
| 4 | ossec.conf downloaded was for v4.9.0 but system runs v4.11.2 | Version mismatch from GitHub URL | Downloaded correct version-matched config for v4.11.2 |
| 5 | `archives.log` empty even after syslog arrived | Archive logging not enabled in default config | Added `<logall>yes</logall>` and `<logall_json>yes</logall_json>` to `<global>` section |
| 6 | allowed-ips pointed to 10.10.10.1 (LAN) but syslog arrives from WAN | OPNsense sends syslog from its WAN IP (192.168.58.x), not LAN | Changed `<allowed-ips>` to `192.168.58.0/24` to cover the DHCP-assigned WAN range |

### Verification
- `sudo ss -ulnp | grep 514` — confirmed Wazuh listening on UDP 514
- `sudo tcpdump -i any udp port 514 -c 10` — captured packets from 192.168.58.123 (OPNsense WAN)
- `sudo tail -f /var/ossec/logs/archives/archives.log` — live log lines confirmed appearing
- Wazuh Dashboard — OPNsense filterlog entries confirmed visible with:
  - `predecoder.hostname: FW-01.localdomain`
  - `decoder.name: pf`
  - `rule.id: 87702` (Multiple pfSense firewall blocks)

---

## Step 6E — Lab Connectivity Incident (Mid-Phase)

### What Happened
Mid-phase, all three Windows endpoints (WS-01, WS-02, DC-01) lost internet access and could not ping each other. SOC-01 also could not ping FW-01.

### Root Cause Analysis

| Symptom | Root Cause |
|---------|-----------|
| Endpoints can't reach internet | OPNsense default LAN "allow all" rule missing |
| DC-01 can reach OPNsense GUI but not ping it | Anti-lockout rule always allows HTTPS; ICMP was blocked |
| Endpoints can't ping each other (same subnet) | Windows Firewall blocking ICMP — machines on "Public" profile |
| SOC-01 can't ping FW-01 | WAN interface blocks all inbound by default — expected behavior |

### Fixes Applied

**OPNsense — Recreate Default LAN Rule:**
`Firewall → Rules → LAN → Add`

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | LAN |
| Protocol | any |
| Source | LAN net |
| Destination | any |
| Description | Default allow LAN to any |

**Windows Endpoints — Re-enable ICMP:**
```powershell
Set-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)" -Enabled True -Profile Any
```

**Windows Endpoints — Restore Domain Profile:**
```powershell
nltest /sc_reset:corp.lab
```

---

## Step 6F — Enable Script Block Logging on DC-01 and Add Custom Wazuh Alert Rule

### Objective
DC-01 was not covered by `Workstation-Logging-Policy` (that GPO only targets `OU=Workstations`). Script Block Logging had to be enabled on DC-01 separately, and a custom Wazuh rule was needed to promote Event ID 4104 from archived-only to alertable.

### Problem: DC-01 Missing Script Block Logging
`Workstation-Logging-Policy` is linked to `OU=Workstations,OU=Corp`. DC-01 lives in `OU=Domain Controllers` and receives only `Default Domain Controllers Policy` and `Default Domain Policy`. No GPO was pushing Script Block Logging to it.

**I applied the following fix:** Script Block Logging enabled on DC-01 via the `Default Domain Controllers Policy` GPO:

    GPMC → Default Domain Controllers Policy → Computer Configuration
    → Policies → Administrative Templates → Windows Components
    → Windows PowerShell → Turn on PowerShell Script Block Logging → Enabled

Verified with `gpresult /r /scope:computer` on DC-01 — confirmed `Default Domain Controllers Policy` applied. Event ID 4104 confirmed locally with `Get-WinEvent`.

### Problem: 4104 Events in Archives But Not in Alerts
Wazuh has no built-in rule for PowerShell Event ID 4104. Events were reaching `archives.json` but never appearing in `alerts.json` because no rule matched them at the minimum alert level.

I confirmed via:
```bash
sudo grep -a '"eventID":"4104"' /var/ossec/logs/archives/archives.json | grep "DC-01" | tail -5
# Result: binary file matches (events present — use -a flag to force text mode)
```

**I applied the following fix:** Custom rule added to `/var/ossec/etc/rules/local_rules.xml` via Wazuh Dashboard GUI:

```xml
<group name="windows,powershell,">
  <rule id="100010" level="6">
    <if_sid>60000</if_sid>
    <field name="win.system.eventID">^4104$</field>
    <description>PowerShell Script Block Logging: script block captured (Event 4104)</description>
    <mitre>
      <id>T1059.001</id>
    </mitre>
  </rule>
</group>
```

Rule added via: `Wazuh Dashboard → Management → Rules → Manage rules files → local_rules.xml`

### Problem: Duplicate `<logall>` Entries in ossec.conf
The Phase 6 fix for Issue #35 appended `<logall>yes</logall>` to a config that already had `<logall>no</logall>` in the default block. Two conflicting entries existed. Wazuh uses the last value encountered (`yes` was winning), but the config was messy.

**I applied the following fix:** Removed the first `<logall>no</logall>` and `<logall_json>no</logall_json>` lines from `ossec.conf`. Kept only the `yes/yes` block.

### Verification
- `Write-Output "4104 alert rule test from DC-01"` on DC-01 → Event 4104 generated locally ✅
- Base64 decode command `[System.Convert]::FromBase64String("VGhpcyBpcyBhIHRlc3Q=")` logged and visible in Wazuh Dashboard GUI ✅
- `sudo grep -a '"eventID":"4104"' /var/ossec/logs/alerts/alerts.json | grep "DC-01" | tail -3` → returns events with `"description":"PowerShell Script Block Logging: script block captured (Event 4104)"` and `"level":6` ✅
- Alert visible in Wazuh Dashboard under Security Events, filtered by `rule.id: 100010` ✅

### Custom Wazuh Detection Rules (local_rules.xml)

| Rule ID | Level | Description | MITRE |
|---------|-------|-------------|-------|
| 100010 | 6 (Informational) | All PowerShell Script Block events (Event 4104) | T1059.001 |

**Note on tiered rules (100011–100014):** Tiered rules for higher-severity PowerShell activity were designed but not yet added. These would escalate alerts based on suspicious keywords:

| Rule ID | Level | Trigger Keywords |
|---------|-------|-----------------|
| 100011 | 10 | `Invoke-WebRequest`, `DownloadString`, `Net.WebClient` (download cradles) |
| 100012 | 10 | `-EncodedCommand`, `FromBase64String`, `GZipStream` (obfuscation) |
| 100013 | 12 | `Invoke-Mimikatz`, `sekurlsa`, `lsadump` (credential access) |
| 100014 | 14 | `Invoke-Shellcode`, `amsiInitFailed`, `Disable-Amsi` (AMSI bypass / exploitation) |

These will be added in Phase 7 — Detection Engineering.

### Issues Resolved

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | DC-01 not generating Event 4104 | Workstation-Logging-Policy GPO scope excludes OU=Domain Controllers | Enabled Script Block Logging in Default Domain Controllers Policy |
| 2 | 4104 events archived but not alerting | No built-in Wazuh rule for Event ID 4104 | Added custom rule 100010 (Level 6) to local_rules.xml |
| 3 | Duplicate `<logall>` entries in ossec.conf | Phase 6 fix appended `yes` block without removing the existing `no` block | Removed the first `no/no` block, kept only `yes/yes` |

---

## Step 6G — ICMPv4 Firewall Rule — GPO vs Local Scope Investigation

### Objective
Determine whether the ICMPv4 inbound allow rule (applied during Step 6E to restore endpoint connectivity) was added to the `Workstation-Logging-Policy` GPO or was a local-only change, and correct the documentation accordingly.

### Investigation
`gpresult /r /scope:computer` on WS-01 and WS-02 confirmed `Workstation-Logging-Policy` was applying — but `gpresult /r` does not show individual rule settings within a GPO.

`Get-NetFirewallRule -DisplayName "*Echo Request*" | Where-Object {$_.PolicyStoreSource -eq "GroupPolicy"}` returned **empty output** on WS-01. This confirmed the ICMP rule was **not** in any GPO — it was a local `PersistentStore` change only.

### Failed GPO Attempt
I attempted to create a separate `Workstation-Firewall-Policy` GPO for the ICMP rule (best practice: single-purpose GPOs). During testing:

- GPO was accidentally linked at the **domain root** instead of `OU=Workstations,OU=Corp` — DC-01 received it incorrectly
- The ICMP inbound rule was never actually added to the GPO before testing (GPO was empty)
- Tests were run on DC-01 instead of the intended WS-02

I verified connectivity was fine throughout (nothing broke), but the GPO test was invalid. I deleted the GPO rather than fixing it, since for a 2-workstation lab the local rules are sufficient.

### Resolution
ICMPv4 rule remains as **local configuration only** (PersistentStore, persists across reboots). Documentation corrected:
- Removed ICMPv4 from `Workstation-Logging-Policy` GPO description
- Documented as local-only setting applied during Phase 6

**Test OU cleanup:** `OU=GPO-Test` created during testing was removed:
```powershell
Set-ADOrganizationalUnit -Identity "OU=GPO-Test,OU=Corp,DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=GPO-Test,OU=Corp,DC=corp,DC=lab" -Confirm:$false
```

### Final GPO Architecture

| GPO Name | Linked To | Key Settings |
|----------|-----------|-------------|
| Default Domain Policy | corp.lab (domain root) | Default password and account policies |
| Default Domain Controllers Policy | OU=Domain Controllers | PowerShell Script Block Logging (added Phase 6) |
| Workstation-Logging-Policy | OU=Workstations,OU=Corp | Audit policies, PowerShell Script Block Logging, Module Logging, command line in process creation (4688) |

---

## Phase 6 Final Verification

### All Phase 6 Deliverables Confirmed

| Task | Status | Evidence |
|------|--------|---------|
| Wazuh agents enrolled on DC-01, WS-01, WS-02 | ✅ | All three Active in Wazuh Dashboard |
| Log ingestion verified (Sysmon, PowerShell, Windows Security) | ✅ | Dashboard queries returning events from all three agents |
| Velociraptor clients enrolled on DC-01, WS-01, WS-02 | ✅ | Clients connected |
| OPNsense logs forwarded to Wazuh | ✅ | filterlog entries from FW-01.localdomain visible in Dashboard |
| Script Block Logging enabled on DC-01 | ✅ | Event 4104 confirmed in archives.json and alerts.json |
| Custom Wazuh rule 100010 added for Event 4104 | ✅ | Alerts visible in Dashboard under rule.id: 100010 |
| Duplicate `<logall>` entries removed from ossec.conf | ✅ | Single `yes/yes` block confirmed |
| ICMPv4 rule scope corrected in documentation | ✅ | Confirmed local-only (PersistentStore); GPO description corrected |

### Final Telemetry Architecture

| Source | Host(s) | Log Type | Destination |
|--------|---------|---------|-------------|
| Windows Security Logs | DC-01, WS-01, WS-02 | 4624, 4625, 4688, etc. | Wazuh (SOC-01) |
| Sysmon | WS-01, WS-02, DC-01 | Event ID 1, 3, 7, 11, etc. | Wazuh (SOC-01) |
| PowerShell Script Block | DC-01, WS-01, WS-02 | Event ID 4104 | Wazuh (SOC-01) |
| OPNsense Firewall | FW-01 | filterlog, syslog | Wazuh (SOC-01) |
| Endpoint Artifacts | DC-01, WS-01, WS-02 | On-demand collection | Velociraptor (IR-01) |

### Key Configuration Files Modified

| File | Host | Change |
|------|------|--------|
| `C:\Program Files (x86)\ossec-agent\ossec.conf` | WS-01, WS-02, DC-01 | Added Sysmon + PowerShell `<localfile>` blocks |
| `/var/ossec/etc/ossec.conf` | SOC-01 | Added syslog `<remote>` block; enabled `<logall>` in `<global>`; removed duplicate `<logall>no</logall>` block |
| `/var/ossec/etc/rules/local_rules.xml` | SOC-01 | Added custom rule 100010 (Level 6) for PowerShell Event 4104 |
| OPNsense Logging Targets | FW-01 | Added UDP syslog target → 192.168.58.60:514 |
| Default Domain Controllers Policy GPO | DC-01 | Enabled PowerShell Script Block Logging |

---

## Phase 6 — Complete ✅

All telemetry sources are flowing end-to-end. SOC-01 receives Windows Security, Sysmon, and PowerShell events from all three domain endpoints (including DC-01 after GPO fix), and OPNsense firewall logs from FW-01. Velociraptor is enrolled on all Windows machines for on-demand forensic collection. A custom Wazuh rule (100010) promotes all PowerShell Script Block events to alertable Level 6 events tagged with MITRE T1059.001. Tiered detection rules (100011–100014) are designed and ready for Phase 7 — Detection Engineering.