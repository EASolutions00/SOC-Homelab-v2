\# Lab Inventory — SOC Homelab v2



\## 1. Physical Hosts



\### PVE-01 — Proxmox Hypervisor (Dedicated Lab Host)

\- \*\*Hardware:\*\* Dell OptiPlex 3090

\- \*\*CPU:\*\* i5-10500T (6C/12T)

\- \*\*RAM:\*\* 40 GB

\- \*\*Storage:\*\*

&#x20; - 256 GB NVMe — Proxmox OS + fast VM storage (thin pool)

&#x20; - 500 GB HDD — bulk VM storage, ISOs, backups

\- \*\*Role:\*\* Single hypervisor for all lab VMs

\- \*\*IP:\*\* 192.168.58.29

\- \*\*Access:\*\* https://192.168.58.29:8006



\### LAB-WS-01 — Analyst Workstation

\- \*\*Hardware:\*\* Ryzen 9 7950X

\- \*\*RAM:\*\* 64 GB

\- \*\*Role:\*\* Management access (SSH, browser, RDP), documentation, screenshots, GitHub

\- \*\*Note:\*\* No lab VMs run here. All VMs run on PVE-01.



\## 2. Naming Standard



| Category | Pattern | Examples |

|----------|---------|----------|

| Infrastructure | FW-##, SOC-##, IR-##, DOC-## | FW-01, SOC-01, IR-01, DOC-01 |

| Enterprise | DC-##, WS-## | DC-01, WS-01, WS-02 |

| Attacker | ATK-## | ATK-01 |



\*\*Why this naming?\*\*

\- Professional and interview-ready

\- Matches real enterprise conventions

\- No "VICTIM" naming — that implies attacker-centric thinking, not defender-centric



\## 3. VM Inventory



\### Infrastructure VMs (Home LAN — vmbr0)



| VM | ID | OS | IP | Storage | RAM | vCPU | Role | State |

|----|-----|----|----|---------|-----|------|------|-------|

| FW-01 | 100 | OPNsense | WAN: DHCP / LAN: 10.10.10.1 | NVMe | 1 GB | 1 | Firewall / Router | Always-on |

| SOC-01 | 110 | Ubuntu Server | 192.168.58.60 | NVMe | 8 GB | 2 | Wazuh SIEM | Always-on |

| IR-01 | 120 | Ubuntu Server | 192.168.58.61 | HDD | 2 GB | 2 | Velociraptor DFIR | Always-on |

| DOC-01 | 130 | Ubuntu Server | 192.168.58.62 | HDD | 1 GB | 1 | BookStack docs | Always-on |



\### Enterprise / Test VMs (Lab LAN — vmbr1)



| VM | ID | OS | IP | Storage | RAM | vCPU | Role | State |

|----|-----|----|----|---------|-----|------|------|-------|

| DC-01 | 200 | Windows Server 2022 | 10.10.10.5 | HDD | 4 GB | 2 | AD DS + DNS | On-demand |

| WS-01 | 210 | Windows 11 Enterprise | 10.10.10.10 | HDD | 4 GB | 2 | Domain workstation | On-demand |

| WS-02 | 211 | Windows 11 Enterprise | 10.10.10.11 | HDD | 4 GB | 2 | Domain workstation | On-demand |

| ATK-01 | 220 | Kali Linux | 10.10.10.99 | HDD | 2 GB | 2 | Attacker | On-demand |



\### RAM Budget



| Component | RAM |

|-----------|-----|

| Proxmox OS overhead | \~2 GB |

| FW-01 | 1 GB |

| SOC-01 | 8 GB |

| IR-01 | 2 GB |

| DOC-01 | 1 GB |

| DC-01 | 4 GB |

| WS-01 | 4 GB |

| WS-02 | 4 GB |

| ATK-01 | 2 GB |

| \*\*Total (all on)\*\* | \*\*\~28 GB\*\* |

| \*\*Available\*\* | \*\*40 GB\*\* |

| \*\*Headroom\*\* | \*\*\~12 GB\*\* |



\*\*Note:\*\* ATK-01 and workstations are on-demand. Typical running total is \~18 GB (infra only) to \~28 GB (full lab).



\## 4. VM ID Convention



| Range | Category |

|-------|----------|

| 100–149 | Infrastructure |

| 200–249 | Enterprise / workstations / test |

| 300–349 | Temporary / one-off testing |



\## 5. Storage Rules



\### NVMe Thin Pool (256 GB total, Proxmox OS uses \~15–20 GB)

\*\*Allowed:\*\* Proxmox OS, FW-01, SOC-01 ONLY



\*\*Why?\*\* The SIEM (SOC-01) does heavy disk I/O for indexing. The firewall (FW-01) must be responsive. Everything else can tolerate HDD speed.



\### HDD Store (500 GB)

\*\*Allowed:\*\* All other VMs, ISO images, backups, exports



\### Snapshot Policy

\- Take snapshots \*\*only\*\* before major changes

\- \*\*NEVER\*\* include RAM state (learned from v1 thin pool exhaustion)

\- Delete snapshots immediately after successful validation

\- Maximum 1 active snapshot per VM at any time



\*\*Why these rules?\*\*

In v1, RAM-included snapshots and stale snapshots caused the thin pool to hit 83% and then 100%, blocking new VM creation entirely. This is documented in v1 issues #7 and #10.



\## 6. Services



| Service | Host | URL | Ports |

|---------|------|-----|-------|

| Wazuh Dashboard | SOC-01 | https://192.168.58.60 | 443 |

| Wazuh Agent Events | SOC-01 | — | 1514/tcp |

| Wazuh Agent Enrollment | SOC-01 | — | 1515/tcp |

| Velociraptor GUI | IR-01 | https://192.168.58.61:8889 | 8889/tcp |

| Velociraptor Frontend | IR-01 | — | 8000/tcp |

| BookStack | DOC-01 | http://192.168.58.62:6875 | 6875/tcp |

| OPNsense GUI | FW-01 | https://<WAN\_IP>:443 | 443/tcp |



\*\*Important:\*\* Ports 1514, 1515 (Wazuh) and 8000 (Velociraptor) must be allowed through UFW on the respective servers. In v1, only dashboard ports were documented in UFW rules, which created confusion.



