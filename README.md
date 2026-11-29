# SOC Homelab v2 — Detection, Investigation, and Documentation

## Purpose

I built this homelab to develop and demonstrate practical SOC analyst skills.

By the end of this project, I can confidently explain:

- How alerts are generated from endpoint and network telemetry
- How to investigate suspicious activity using a SIEM and DFIR tooling
- What good logging looks like in a Windows/AD environment
- How to collect endpoint evidence during an investigation
- How to document findings clearly and professionally

## Scope

### This lab IS for:
- SOC detection and triage
- Endpoint investigation
- Active Directory security basics
- Analyst documentation and reporting

### This lab is NOT for:
- Malware detonation or sandbox analysis
- Public-facing services or exposure
- Large-scale enterprise simulation
- Replacing professional certifications


## Architecture

| VM | OS | IP | Role | State | Status |
|----|----|----|------|-------|--------|
| FW-01 | OPNsense | WAN: DHCP / LAN: 10.10.10.1 | Firewall / Router | Always-on | Built |
| SOC-01 | Ubuntu Server 24.04 | 192.168.58.60 | Wazuh SIEM/XDR | Always-on | Built |
| IR-01 | Ubuntu Server 24.04 | 192.168.58.61 | Velociraptor DFIR | Always-on | Built |
| DOC-01 | Ubuntu Server 24.04 | 192.168.58.62 | BookStack Documentation | Always-on | Built |
| DC-01 | Windows Server 2025 | 10.10.10.5 | AD DS + DNS (corp.lab) | On-demand | Built |
| WS-01 | Windows 11 Enterprise | 10.10.10.10 | Domain workstation (Sysmon, audit policies, PS logging) | On-demand | Built |
| WS-02 | Windows 11 Enterprise | 10.10.10.11 | Domain workstation (Sysmon, audit policies, PS logging) | On-demand | Built |
| ATK-01 | Kali Linux | 10.10.10.99 | Attacker (scenario use only) | On-demand | Built |

## Network Design

- **Home LAN (192.168.58.0/24):** Infrastructure management — Proxmox, Wazuh, Velociraptor, BookStack, analyst PC
- **Lab LAN (10.10.10.0/24):** Isolated enterprise segment — AD, workstations, attacker — behind OPNsense

## Tools

| Tool | Purpose | Host |
|------|---------|------|
| OPNsense | Network segmentation, firewall logs | FW-01 |
| Wazuh 4.11.2 | SIEM / XDR / centralized log analysis | SOC-01 |
| Velociraptor 0.75.6 | DFIR / endpoint evidence collection | IR-01 |
| BookStack | Documentation / runbooks / case notes | DOC-01 |
| Sysmon | Endpoint telemetry (process, network, file) | WS-01, WS-02, DC-01 |
| Windows Audit Policies | Authentication, privilege, and process events | WS-01, WS-02, DC-01 |

## Phases

| Phase | Description | Status |
|-------|-------------|--------|
| Phase 0 | Define scope, structure, design documents | Complete |
| Phase 1 | Proxmox platform + storage + networking | Complete |
| Phase 2 | OPNsense firewall and network perimeter | Complete |
| Phase 3 | SOC tools — Wazuh, Velociraptor, BookStack | Complete |
| Phase 4 | Active Directory + storage swap | Complete |
| Phase 5 | Windows endpoints — domain join + logging | Complete |
| Phase 6 | Telemetry — agent enrollment + log validation | Complete |
| Phase 7 | Detection — 5 core investigation scenarios | In progress (1 of 5) |
| Phase 8 | Investigation — Wazuh + Velociraptor workflow | Started (Scenario 01) |
| Phase 9 | Knowledge base — runbooks + case reports | Planned |
| Phase 10 | Portfolio packaging + interview readiness | Planned |

## Success Criteria

I consider this lab complete when:

- [x] AD deployed with realistic users and groups
- [x] Two workstations domain-joined with Sysmon + PowerShell logging
- [x] Sysmon and Windows Security events visible in Wazuh
- [x] Velociraptor clients enrolled and collecting artifacts
- [x] OPNsense logs forwarded to Wazuh
- [ ] 5 investigation scenarios completed and documented
- [ ] 3+ runbooks written in BookStack
- [ ] 5 case reports published
- [ ] ATT&CK mapping table created
- [ ] All findings explainable in interview format

## Key Lessons from v1

This is a rebuild of https://github.com/EASolutions00/SOC-Homelab-v1-Archive.
Key improvements in v2:

| v1 Gap | v2 Fix |
|--------|--------|
| No AD / DC-01 never built | DC-01 with corp.lab domain is a core phase |
| VICTIM-01/02 naming | Renamed to WS-01/WS-02 for realism |
| Documentation drifted from reality | Design-first approach; docs written before building |
| Stopped at infrastructure; no analyst work | 5 investigation scenarios + case reports are required |
| Planned networks never implemented | Only 2 networks (Home LAN + Lab LAN) — intentionally simple |
| .gitignore was misnamed | .gitignore created and verified as first file in repo |
| Thin pool storage issues | Two-disk architecture with strict storage placement rules |

## Disclaimer

This lab is for educational and professional development purposes only.
All simulated attacks are performed in an isolated environment against systems I own.

