\# IP Plan — SOC Homelab v2



\## Networks



| Network | Subnet | CIDR | Bridge | Gateway | Purpose |

|---------|--------|------|--------|---------|---------|

| Home LAN | 192.168.58.0 | /24 | vmbr0 | 192.168.58.1 (home router) | Infrastructure management |

| Lab LAN | 10.10.10.0 | /24 | vmbr1 | 10.10.10.1 (OPNsense LAN) | Isolated enterprise segment |



\## Why Only Two Networks



In v1, four additional networks were planned (MGMT, CORP, SERVER, ATTACK) but none were implemented.

In v2, we use exactly two networks because:



1\. Two networks are enough to demonstrate segmentation

2\. Additional VLANs add complexity without adding detection value at this stage

3\. This matches what you can explain clearly in an interview

4\. OPNsense still provides real NAT, routing, and firewall functionality between the two



\## Home LAN Assignments (192.168.58.0/24)



| IP | Host | Role |

|----|------|------|

| 192.168.58.1 | Home Router | Gateway, DNS upstream |

| 192.168.58.29 | PVE-01 | Proxmox hypervisor |

| 192.168.58.60 | SOC-01 | Wazuh SIEM |

| 192.168.58.61 | IR-01 | Velociraptor DFIR |

| 192.168.58.62 | DOC-01 | BookStack |

| DHCP range | FW-01 WAN | OPNsense WAN interface |



\## Lab LAN Assignments (10.10.10.0/24)



| IP | Host | Role |

|----|------|------|

| 10.10.10.1 | FW-01 LAN | OPNsense LAN gateway |

| 10.10.10.5 | DC-01 | Domain Controller |

| 10.10.10.10 | WS-01 | Domain workstation |

| 10.10.10.11 | WS-02 | Domain workstation |

| 10.10.10.99 | ATK-01 | Attacker |

| 10.10.10.100–200 | DHCP range | Dynamic clients (if any) |



\## Traffic Flow Rules



| From | To | Path | Status |

|------|----|------|--------|

| Lab LAN → Internet | Via OPNsense NAT | Works (outbound NAT) |

| Lab LAN → Home LAN infra | Via OPNsense NAT | Works (agents reach Wazuh/Velociraptor) |

| Home LAN → Lab LAN | No route (by design) | Blocked unless port forward configured |

| Main PC → Infra VMs | Direct on Home LAN | Works (SSH, HTTPS) |

| Main PC → Lab LAN VMs | Not direct | Use RDP through OPNsense port forward, or access from LAN-side VM |



\## DNS Plan



| Network | DNS Server | Notes |

|---------|------------|-------|

| Home LAN | 192.168.58.1 (home router) | Default for all infra VMs |

| Lab LAN | 10.10.10.5 (DC-01) | After AD is deployed; DC-01 is authoritative for corp.lab |

| Lab LAN fallback | 10.10.10.1 (OPNsense) | Before AD exists, or if DC-01 is down |



